# Configuration reference

Every user-facing knob in [Code.gs](../Code.gs) and [filters.gs](../filters.gs).

## `Code.gs` — settings block (lines ~24-53)

### `sourceCalendars` (required)

Array of `[icsUrl, targetCalendarName, optionalColorId]` triples. Multiple rows may map to the same target — they're grouped automatically by `condenseCalendarMap()`.

```js
var sourceCalendars = [
  ["https://example.com/cal1.ics", "Work", "11"],   // colorId optional, see CalendarApp.EventColor
  ["https://example.com/cal2.ics", "Personal"],
  ["https://example.com/cal3.ics", "Work"]          // merges into the same target as row 1
];
```

### Frequency / triggers

| Variable | Default | Notes |
| --- | --- | --- |
| `howFrequent` | `15` | Minutes between syncs. Rounded up to 5/10/15/30 or to whole hours after 30. Hard cap at 1440 (24h). |

### What to write to Google Calendar

| Variable | Default | Effect |
| --- | --- | --- |
| `addEventsToCalendar` | `true` | Create new events. Set `false` for a dry-run via the log. |
| `modifyExistingEvents` | `true` | Re-apply changes to events the script already created. |
| `removeEventsFromCalendar` | `true` | Delete events the script created if they vanish from the source. |
| `removePastEventsFromCalendar` | `true` | Whether the cleanup above also removes past events. |

### Event content rendering

| Variable | Default | Effect |
| --- | --- | --- |
| `addAlerts` | `"yes"` | `"yes"` = use ICS `VALARM`s; `"no"` = no reminders; `"default"` = use the calendar's default reminders. |
| `addOrganizerToTitle` | `false` | Prefix `summary` with the organiser's CN. |
| `descriptionAsTitles` | `false` | Use the ICS description as the event title. |
| `addCalToTitle` | `false` | Prefix `summary` with the source calendar name (`X-WR-CALNAME` / `NAME`). |
| `addAttendees` | `false` | Carry attendees over (causes Google to send invites — usually unwanted for syncs). |
| `defaultAllDayReminder` | `-1` | Minutes-before for all-day events. `-1` = no reminder. Range 0–40320. |
| `overrideVisibility` | `""` | `"default"`, `"public"`, `"private"`, `"confidential"`. Empty falls back to the ICS `CLASS` value. |
| `addTasks` | `false` | Process `VTODO` components into Google Tasks. |

### Summary email

| Variable | Default | Effect |
| --- | --- | --- |
| `emailSummary` | `false` | Send an email after each run that changed anything. |
| `email` | `""` | Recipient. `emailSummary` is silently disabled if empty. |
| `customEmailSubject` | `""` | Optional subject override. Default: `"GAS-ICS-Sync Execution Summary"`. |
| `dateFormat` | `"YYYY-MM-DD"` | One of `YYYY-MM-DD`, `DD-MM-YYYY`, `MM-DD-YYYY`, with separator `-`, `/`, or `.`. |

### Internal — don't tune unless you know what you're doing

| Variable | Purpose |
| --- | --- |
| `defaultMaxRetries = 10` | Max retry count for `callWithBackoff`. |
| `calendarEvents`, `calendarEventsIds`, `icsEventsIds`, `calendarEventsMD5s`, `recurringEvents`, `targetCalendarId`, `targetCalendarName` | Per-calendar state. Reset at the top of each loop iteration. |
| `addedEvents`, `modifiedEvents`, `removedEvents` | Per-session state for the summary email. |
| `reportOverallFailure` | Set to `true` on caught errors to fail the run loudly. |

## `filters.gs`

The file is ~ docstring + `var filters = []`. Filter shape:

```js
{
  parameter:  "summary" | "description" | "categories" | "dtstart" | "dtend" | …,
  type:       "include" | "exclude",
  comparison: "equals" | "begins with" | "contains" | "regex" | "<" | ">",
  criterias:  ["..."],   // ignored for "<"/">"
  offset:     0          // days from now, only for date comparisons
}
```

Common patterns from the file's docstring:

- **Hide-pending** → `{ parameter: "summary", type: "exclude", comparison: "regex", criterias: ["^Pending:", "cancelled"] }`
- **Future-only** (recreates the old `onlyFutureEvents` flag) → `{ parameter: "dtend", type: "include", comparison: ">", offset: 0 }`
- **Look-ahead window** → `{ parameter: "dtstart", type: "exclude", comparison: ">", offset: 14 }`

## `appsscript.json`

Don't edit `timeZone: "Etc/GMT"` casually — see [timezone-handling.md](timezone-handling.md). The OAuth scopes and advanced services are wired correctly for the current code; if you add a new Google API call, you'll need to extend them and re-authorise.
