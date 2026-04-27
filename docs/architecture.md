# Architecture

## Runtime model

The script lives entirely inside Google Apps Script. There is no server, no DB, and no local state beyond a few entries in `PropertiesService`.

```
        Time-based trigger (every N minutes)
                    │
                    ▼
              startSync()                       ◄── Code.gs
                    │
                    ▼
   ┌────────────────┴───────────────────────────────────────────┐
   │                                                            │
   ▼                                                            ▼
fetchSourceCalendars()  ───►  parseResponses()  ───► processEvent() / processEventInstance()
   (HTTP GET ICS feeds)        (ICAL.js parse +         (build Calendar.Event resource,
                                filterResults +          insert / update / patch)
                                fix recurrence-ids)
                                                                │
                                                                ▼
                                                processEventCleanup()
                                                (delete events removed from source)
                                                                │
                                                                ▼
                                              (optional) processTasks() / sendSummary()
```

All of these helpers live in [Helpers.gs](../Helpers.gs).

## State

| Where | What |
| --- | --- |
| `PropertiesService.getUserProperties()` `LastRun` | UNIX millis of the last `startSync()` start. Used for a 6-minute lockout against overlapping runs. |
| Module-level `var calendarEvents`, `calendarEventsIds`, `icsEventsIds`, `calendarEventsMD5s`, `recurringEvents`, `targetCalendarId`, `targetCalendarName` | Per-target-calendar working state. **Reset at the top of each iteration** of the source-calendar loop in `startSync()`. |
| Module-level `addedEvents`, `modifiedEvents`, `removedEvents` | Per-session summary state. **Not reset** between calendars; flushed once at the end via `sendSummary()`. |
| `reportOverallFailure` | Module-level boolean. Set to `true` on any caught error so the GAS Executions dashboard can surface a failure even though the run completes. |
| Google Calendar event `extendedProperties.private` | Source-of-truth tag that an event was written by this script. Stored fields: `fromGAS=true`, `id` (ICS UID), `MD5` (digest of the source ICAL component), and optionally `rec-id` for recurrence overrides. |

The `fromGAS=true` extended property is critical: every list/cleanup query filters on it, so the script never touches events that weren't authored by it.

## How identity works

- **Per-event identity** is the ICS `UID`. If a source event has no `UID`, `parseResponses()` synthesises one as the MD5 of the component's text (line ~248 in `Helpers.gs`).
- **Per-recurrence-instance identity** combines `UID` and the `RECURRENCE-ID`, joined with `_`. See `extendedProperties.private["rec-id"]`.
- **Change detection** is the MD5 digest of the parsed ICAL component (with `DTSTAMP` stripped, since DTSTAMP changes on every Outlook export). If the digest already exists in the target calendar's `MD5` extended property, the event is skipped — no API call.

## OAuth scopes (appsscript.json)

| Scope | Why |
| --- | --- |
| `script.scriptapp` | Manage script-owned triggers. |
| `tasks` | Create Google Tasks (only used when `addTasks = true`). |
| `script.send_mail` | Send the optional summary email. |
| `calendar` | Read & write Google Calendar events. |
| `script.external_request` | `UrlFetchApp.fetch` against ICS URLs. |

The advanced services `Calendar` (v3) and `Tasks` (v1) are also enabled in the manifest.
