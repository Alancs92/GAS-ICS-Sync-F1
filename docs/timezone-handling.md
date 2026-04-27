# Timezone handling

This is the area you'll be modifying, so it gets its own page.

## Three timezones in play

| Name | Source | Used for |
| --- | --- | --- |
| **`calendarTz`** | `Calendar.Settings.get("timezone").value` | The target Google Calendar's display timezone. Used as the floating-time fallback in `validateTimeZone()` and for `RRULE UNTIL=` UTC adjustment in `parseRecurrenceRule()`. |
| **Event TZID** | `DTSTART;TZID=…`, `DTEND;TZID=…`, etc. on each VEVENT | Tells the parser how to interpret the local datetime in the event. Passed to `validateTimeZone()` as the first arg. |
| **Floating** | `DTSTART:20260427T090000` (no TZ) | Means "wall-clock time, no zone". Treated as `calendarTz` per RFC 5545. |

## The mapping pipeline

Source ICS arrives as raw text. As of [the timezone fix](#why-the-pre-parse-rewrite-exists), the text is normalised **before** ICAL.js sees it, so Google never receives a Windows-style TZID. The full pipeline:

0. **Pre-parse normalisation** — `normalizeIcsTimezones(icsText)` in [Helpers.gs](../Helpers.gs) rewrites `TZID:Win…` and `TZID=Win…` to their IANA equivalents using `tzidreplace`. Runs once per fetched feed inside `fetchSourceCalendars`. Fixes the Outlook→Google "everything shows as UTC+0" bug at the source.
1. **`ICAL.parse(resp)` → JCAL** — ICAL.js parses the (now-normalised) file, including any `VTIMEZONE` blocks. If a VEVENT has `DTSTART;TZID=Australia/Sydney:…` and the file defines a `VTIMEZONE` with that exact TZID, ICAL.js will use the rules from that VTIMEZONE block. Otherwise it leaves the TZID as a string.
2. **Register VTIMEZONEs** — [Helpers.gs:219-222](../Helpers.gs):
   ```js
   var vtimezones = component.getAllSubcomponents("vtimezone");
   for (var tz of vtimezones){ ICAL.TimezoneService.register(tz); }
   ```
   This is what lets `ICAL.Time` instances resolve a Windows-named TZ when the feed bundles its own VTIMEZONE.
3. **Per-event conversion at write time** — when `createEvent()` builds the Google Calendar resource, it calls `validateTimeZone(icalEvent.startDate.timezone || icalEvent.startDate.zone, calendarTz)` and stores the result in `start.timeZone` / `end.timeZone`.

## `validateTimeZone()` — the chokepoint

[Helpers.gs:1015-1028](../Helpers.gs):

```js
function validateTimeZone(tzid, calendarTz){
  tzid = tzid.toString();
  let IanaTZ;
  if (tzids.indexOf(tzid) == -1){            // not a valid IANA name
    if (tzid in tzidreplace){                //   maybe a Windows name?
      IanaTZ = tzidreplace[tzid];            //   map it
    }
    else{                                    //   nope: floating time
      IanaTZ = calendarTz;
    }
    Logger.log("Converting ICS timezone " + tzid + " to Google Calendar (IANA) timezone " + IanaTZ);
  }
  return IanaTZ || tzid;
}
```

So Google Calendar **only ever sees IANA TZIDs**. Anything Windows-shaped is converted; anything unrecognised falls back to the calendar's own timezone.

## Other places `tzidreplace` is consulted

| Function | What it does |
| --- | --- |
| `parseResponses` (recurrence-id normalisation) — [Helpers.gs:255-263](../Helpers.gs) | When a VEVENT has `RECURRENCE-ID;TZID=Win…`, swap to IANA before computing the UTC offset that turns the recurrence-id into a `Z`-suffixed string. |
| `parseRecurrenceRule` — [Helpers.gs:1037-1098](../Helpers.gs) | For each `RRULE`/`EXRULE`/`EXDATE`/`RDATE` that carries a `TZID` parameter, replace Windows names with IANA names before serialising back via `toICALString()`. |

## Why the pre-parse rewrite exists

Without `normalizeIcsTimezones()`, Outlook 365 feeds shipped with `TZID=AUS Eastern Standard Time` (a Windows name, not IANA) caused Google Calendar to silently fall back to UTC, so every event displayed in UTC+0 in Google Calendar and Notion Calendar.

The previous post-parse `validateTimeZone()` did remap the TZID when building the Calendar.Event resource — but only for `start`/`end`. Some feeds carry inline `TZID=` parameters in places the post-parse converters don't visit, and ICAL.js's `TimezoneService` registers VTIMEZONE blocks under whatever name the source uses. Rewriting at the text level upstream of `ICAL.parse` is the simplest, most thorough fix.

Two notable side effects:

1. **VTIMEZONE definitions are renamed too.** A `BEGIN:VTIMEZONE\nTZID:AUS Eastern Standard Time` becomes `…TZID:Australia/Sydney`. ICAL.js then registers the Windows-zone *rules* under the IANA name, overriding its built-in zone for the duration of the parse. Usually harmless — the rules in Outlook's VTIMEZONE blocks closely match IANA — but worth knowing if you ever see DST edge-case drift.
2. **`validateTimeZone()` takes the fast path** for every normalised TZID, since `tzids.indexOf(tzid) != -1` returns true. The post-parse remap is now mostly redundant for Windows zones, but it stays in place as a safety net for any TZID that slips through (e.g. exotic CLDR-only zones we ever decide not to rewrite).

### Function summary

| Function | Where | When it runs |
| --- | --- | --- |
| `normalizeIcsTimezones(icsText)` | [Helpers.gs](../Helpers.gs), called from `fetchSourceCalendars` | Once per feed, immediately after the ICS text is extracted, before `ICAL.parse`. Sorts `tzidreplace` keys longest-first as a defensive measure against substring overlap. |
| `validateTimeZone(tzid, calendarTz)` | [Helpers.gs:1050-ish](../Helpers.gs), called from `createEvent` | Per-event, when assembling `start.timeZone` / `end.timeZone`. Still the floating-time fallback path (`calendarTz`). |

## Knobs to flip if you're debugging TZ issues

- Set `Logger.log` calls in `validateTimeZone` and `parseRecurrenceRule` to print the raw vs. mapped TZID — already there.
- Inspect `appsscript.json`'s `timeZone` (`Etc/GMT`) — this affects log timestamps and `Utilities.formatDate(jsTime, "Etc/GMT", …)` calls in `parseResponses` / `createEvent`. Don't change to a non-UTC value unless you also audit the offset math.
- `Calendar.Settings.get("timezone").value` is the user's *Google Calendar* timezone (set at calendar.google.com), not the script's. This is what floating events end up displaying as.
