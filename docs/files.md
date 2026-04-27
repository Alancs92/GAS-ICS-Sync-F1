# Files reference

## [Code.gs](../Code.gs) — 255 lines

Entry points and user configuration only. Everything below the `DO NOT EDIT BELOW HERE` banner is the trigger plumbing and the top-level `startSync()` orchestrator.

| Function | Purpose |
| --- | --- |
| `install()` | Idempotent setup: deletes prior triggers, schedules a new `startSync` trigger using `getValidTriggerFrequency(howFrequent)`, fires one `startSync` after 1 second, schedules a daily `checkForUpdate`. |
| `uninstall()` | Removes all script-owned triggers via `deleteAllTriggers()`. |
| `startSync()` | Master loop. Locks via `PropertiesService.LastRun` (skip if a run is in progress and started <6 min ago). For each entry in `sourceCalendars`: resets per-calendar globals, fetches ICS, lists existing GCal events, parses ICS, processes events, cleans up removed events, processes recurring instance overrides. Sends summary email if changes were made. |

User-configurable at module scope: `sourceCalendars`, `howFrequent`, `addEventsToCalendar`, `modifyExistingEvents`, `removeEventsFromCalendar`, `removePastEventsFromCalendar`, `addAlerts`, `addOrganizerToTitle`, `descriptionAsTitles`, `addCalToTitle`, `addAttendees`, `defaultAllDayReminder`, `overrideVisibility`, `addTasks`, `emailSummary`, `email`, `customEmailSubject`, `dateFormat`. See [config-reference.md](config-reference.md).

## [Helpers.gs](../Helpers.gs) — 1352 lines

The whole sync engine. Functions in source order:

| Function | What it does |
| --- | --- |
| `formatDate(date)` | Pretty-print a date string for the summary email per `dateFormat`. |
| `getValidTriggerFrequency(origFrequency)` | Round user-supplied minutes to a value GAS's `everyMinutes` actually accepts (5/10/15/30, then hourly multiples). |
| `String.prototype.includes` | Polyfill — kept for safety. |
| `condenseCalendarMap(calendarMap)` | Turns the `[[icsUrl, targetCal, color], ...]` user list into `[[targetCal, [[icsUrl,color], ...]], ...]` — i.e. groups by target. |
| `deleteAllTriggers()` | Removes triggers whose handler is one of the script's known entry points. |
| `fetchSourceCalendars(sourceCalendarURLs)` | HTTP GETs each URL, repairs Outlook's known malformed-VEVENT bug, returns `[[icsText, colorId], ...]`. Sets `reportOverallFailure` on failure. |
| `setupTargetCalendar(targetCalendarName)` | Finds (or creates) the target calendar by name. Requires `owner` or `writer` access. |
| `parseResponses(responses)` | `ICAL.parse` each feed; register all `VTIMEZONE` blocks with `ICAL.TimezoneService`; collect all `VEVENT`s (filtering out `STATUS:CANCELLED`); run `filterResults()`; assign UIDs to UID-less events; for events with `RECURRENCE-ID`, normalise the recurrence id into a UTC `Z`-suffixed string using `tzidreplace` if needed. Populates the global `icsEventsIds` array. |
| `filterResults(events)` | Apply user-defined `filters` from [filters.gs](../filters.gs). Supports `dtstart`/`dtend` time comparisons (with offset in days) and string properties (regex / equals / begins-with / contains). For excluded recurrence-instances, adds an `EXDATE` to the parent. |
| `modifyRecurrenceEnd(event, referenceDate, filterParameter)` | Truncates an `RRULE`/`RDATE` series to end at `referenceDate`. Used when a date filter excludes "future" instances. |
| `modifyRecurrenceStart(event, referenceDate, filterParameter)` | Trims an `RRULE`/`RDATE` series to start at `referenceDate`. Used to drop past instances. |
| `processEvent(event, calendarTz)` | Build the Calendar.Event with `createEvent()`. If the event has a `RECURRENCE-ID`, defer it to `recurringEvents` (parent must exist first). Otherwise insert (new) or update (existing) via the Calendar advanced service. |
| `createEvent(event, calendarTz)` | Heart of the converter. Maps an `ICAL.Event` → Google `Calendar.Event` JSON: start/end (with TZ via `validateTimeZone`), attendees, status, source URL, summary/description, organiser, location, visibility, transparency, reminders, recurrence rules, color, extendedProperties. Returns `null` if MD5 matches an existing event (no-op). |
| `processEventInstance(recEvent)` | Patches a single recurrence override onto its parent in Google Calendar. Falls back to a `timeMin` lookup if the `rec-id` extended-property query misses. |
| `processEventCleanup()` | Deletes events the script previously added that are no longer present in the source feed. Honours `removePastEventsFromCalendar`. |
| `processTasks(responses)` | When `addTasks=true`, converts `VTODO` components to Google Tasks. |
| `normalizeIcsTimezones(icsText)` | **Pre-parse Windows→IANA TZID rewrite.** Called from `fetchSourceCalendars` once per feed. Reuses `tzidreplace` to substitute every `TZID:Win` and `TZID=Win` in the raw text. Fixes the Outlook-365 → Google Calendar UTC-fallback bug at the source. Keys are sorted longest-first to avoid substring collisions. |
| `validateTimeZone(tzid, calendarTz)` | Per-event safety net. Given an arbitrary `tzid` from a parsed ICS event: if it's already in `tzids` (valid IANA), return it as-is; if it's a Windows name in `tzidreplace`, return the IANA mapping; otherwise return `calendarTz` (treat as floating time). After the pre-parse rewrite this is now mostly the floating-time fallback path. |
| `parseRecurrenceRule(vevent, utcOffset)` | Extracts `RRULE`/`EXRULE`/`EXDATE`/`RDATE` strings. Replaces Windows TZIDs via `tzidreplace`. Adjusts `UNTIL=` from local time to the calendar's UTC equivalent. |
| `parseAttendeeName / Mail / Resp(veventString)` | Regex extractors for attendee fields. |
| `parseNotificationTime(notificationString)` | Convert an ISO-8601 duration like `-PT15M` to minutes. |
| `sendSummary()` | Build & send the optional HTML email with added/modified/removed events. |
| `callWithBackoff(func, maxRetries)` | Standard exponential-backoff wrapper used for every Calendar API call. Catches transient API errors. |
| `checkForUpdate()` | Compares the deployed script version to the latest GitHub release; logs/emails a notice when out of date. |

## [filters.gs](../filters.gs) — 41 lines

Defines a single module-level `var filters = []`. Users push filter objects in:

```js
{ parameter, type: "include"|"exclude", comparison, criterias, offset }
```

Comparison: `equals`, `begins with`, `contains`, `regex`, `<`, `>`. Date comparisons (`<` / `>`) only apply to `dtstart` / `dtend`, with `offset` in days from "now". The file ships empty (no filters) — the rest of the file is a docstring with examples.

## [tzid.gs](../tzid.gs) — 730 lines

Two flat data structures, no functions:

- `tzids` — array of every valid IANA timezone name. Used by `validateTimeZone` as a fast membership check.
- `tzidreplace` — object mapping Windows TZ names (e.g. `"AUS Eastern Standard Time"`) to IANA names (e.g. `"Australia/Sydney"`). Sourced from [unicode-org/cldr](https://github.com/unicode-org/cldr/blob/master/common/supplemental/windowsZones.xml) per the file header. Also includes some non-Windows aliases like `"UTC-08"` and `"Z"`.

## [ical.js.gs](../ical.js.gs) — 9362 lines

Vendored copy of [ICAL.js](https://github.com/kewisch/ical.js) — the parser. Treat as third-party; do not edit. Used as `ICAL.parse`, `ICAL.Component`, `ICAL.Event`, `ICAL.Time`, `ICAL.TimezoneService`, `ICAL.RecurExpansion`, `ICAL.helpers.updateTimezones`.

## [appsscript.json](../appsscript.json)

GAS project manifest. Worth knowing:

- `timeZone: "Etc/GMT"` — the **script project's** timezone. Distinct from the target calendar's timezone. `Calendar.Settings.get("timezone").value` reads the calendar's TZ at runtime.
- `runtimeVersion: "V8"` — required for the modern JS used in `Helpers.gs` (arrow funcs, template literals, `let`, etc.).
- `enabledAdvancedServices: Calendar v3, Tasks v1` — these surface as the `Calendar` and `Tasks` globals.
- OAuth scopes — see [architecture.md](architecture.md#oauth-scopes-appsscriptjson).
