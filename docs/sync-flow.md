# Sync flow — what happens during one `startSync()` execution

Annotated walkthrough. Line numbers reference [Helpers.gs](../Helpers.gs) and [Code.gs](../Code.gs) at the time of writing.

## 1. Lock / bail-out — [Code.gs:150-155](../Code.gs)

`startSync()` reads `LastRun` from `PropertiesService`. If a run started <360_000 ms (6 min) ago, log "Another iteration is currently running!" and return. Otherwise stamp `LastRun = now`.

This is a coarse advisory lock — it doesn't prevent concurrent invocations, only consecutive overlapping ones, since GAS may run two triggers in parallel under load. The 6-minute window matches GAS's per-execution time limit.

## 2. Per-target loop — [Code.gs:160](../Code.gs)

`condenseCalendarMap()` regroups the user's `[[icsUrl, targetCal, color], ...]` into `[[targetCal, [[icsUrl, color], ...]], ...]`. Each iteration of the loop processes one **target Google Calendar** (not one source feed):

### 2a. Reset per-calendar globals — [Code.gs:163-170](../Code.gs)

`calendarEvents`, `calendarEventsIds`, `icsEventsIds`, `calendarEventsMD5s`, `recurringEvents` all cleared. Forgetting this reset across iterations would cause cross-calendar contamination.

### 2b. Fetch ICS feeds — [Helpers.gs:130 fetchSourceCalendars](../Helpers.gs)

For each source URL in this target's bucket:
- Replace `webcal://` with `https://`.
- `UrlFetchApp.fetch` with `validateHttpsCertificates: false`, `muteHttpExceptions: true`.
- Try to extract `BEGIN:VCALENDAR…END:VCALENDAR` with a single regex.
- If extraction fails, **apply the Outlook-bug workaround**: scan for `BEGIN:VEVENT` blocks missing `END:VEVENT` and append it; ensure file ends with `END:VCALENDAR`. Re-extract.
- On HTTP non-200, throw → `callWithBackoff` retries with exponential backoff (default 10 attempts).
- On total failure, set `reportOverallFailure = true` and continue.

Returns `[[icsText, colorId], ...]`.

### 2c. Resolve target calendar — [Helpers.gs:184 setupTargetCalendar](../Helpers.gs)

Lists all calendars, finds one whose `summaryOverride || summary` equals `targetCalendarName` and where the user has `owner` or `writer`. If not found, creates a new calendar with the user's primary timezone.

### 2d. List existing GAS-authored events — [Code.gs:184-204](../Code.gs)

Pages through `Calendar.Events.list(targetCalendarId, { showDeleted: false, privateExtendedProperty: "fromGAS=true", maxResults: 2500 })`, accumulating into `calendarEvents`. Then for each, populates parallel arrays:

- `calendarEventsIds[i]` ← `extendedProperties.private["rec-id"]` (recurrence override) or `…["id"]` (UID).
- `calendarEventsMD5s[i]` ← `extendedProperties.private["MD5"]` (used for change detection in `createEvent`).

### 2e. Parse ICS → array of VEVENTs — [Helpers.gs:210 parseResponses](../Helpers.gs)

For each fetched feed:
1. `ICAL.parse(resp)` → jcal array.
2. Wrap in `ICAL.Component`.
3. `ICAL.helpers.updateTimezones(component)` — applies any inline VTIMEZONE definitions.
4. Register every `VTIMEZONE` subcomponent with `ICAL.TimezoneService` so events that reference these custom TZIDs can be resolved later.
5. Collect `getAllSubcomponents("vevent")`.
6. Tag each VEVENT with the source's `colorId` and the source feed's `X-WR-CALNAME` (or `NAME`).

After all feeds: drop `STATUS:CANCELLED` events; run `filterResults()`; for every event, ensure a `UID` (synthesise via MD5 if missing); for events with `RECURRENCE-ID` whose recurrence-id has a `TZID`, **convert to UTC `Z` form** so the recurrence override matches the parent series.

The recurrence-id normalisation (lines ~250–266) is the script's first place that depends on `tzidreplace`: a Windows TZID on a `RECURRENCE-ID` is replaced with its IANA equivalent before computing the UTC offset.

### 2f. Process events — [Code.gs:212-224](../Code.gs)

Look up `calendarTz = Calendar.Settings.get("timezone").value` once (this is the **target calendar's** timezone, used both as the floating-time fallback and for adjusting `RRULE UNTIL=`).

For each parsed VEVENT, call `processEvent(e, calendarTz)`:
- `createEvent()` builds a Calendar.Event JSON — see [files.md](files.md) for the field-by-field mapping.
- If MD5 matches existing → return `null` → skip.
- If event has `RECURRENCE-ID` → defer to `recurringEvents` (handled in step 2h).
- Else: insert (new) or update (existing) via the Calendar API, wrapped in `callWithBackoff`.

### 2g. Cleanup — [Helpers.gs:918 processEventCleanup](../Helpers.gs)

For every existing GAS-authored event in `calendarEvents`, if its id is **not** in `icsEventsIds` AND it's not a recurrence-instance AND (we're allowed to remove past events OR the event is in the future) → delete it.

### 2h. Recurrence instance overrides — [Helpers.gs:866 processEventInstance](../Helpers.gs)

Now that all parent events exist, iterate over `recurringEvents` and `Calendar.Events.update` each override on top of its parent. Falls back to a `timeMin` lookup if the `rec-id` extended-property query returns nothing.

## 3. Summary email — [Code.gs:245-247](../Code.gs)

If anything was added/modified/removed and `emailSummary && email != ""`, call `sendSummary()`.

## 4. Unlock + failure surfacing — [Code.gs:249-255](../Code.gs)

Clear `LastRun = 0`. If any caught error set `reportOverallFailure`, `throw new Error(...)` — this makes the GAS Executions dashboard show a red row even though the run finished.

## Things this flow does NOT do

- It does **not** mutate the raw ICS text before passing it to `ICAL.parse`. All TZID conversion happens **after** parsing — see [timezone-handling.md](timezone-handling.md).
- It does **not** sync events that weren't authored by it. The `fromGAS=true` extended property is the gate.
- It does **not** persist anything across runs except `LastRun` — every run rebuilds its picture of the world from the source feed and the target calendar.
