# GAS-ICS-Sync — Documentation

Internal documentation for this fork of [derekantrican/GAS-ICS-Sync](https://github.com/derekantrican/GAS-ICS-Sync).

This is a Google Apps Script (GAS) project that syncs one or more remote `.ics` / iCal feeds into a target Google Calendar on a recurring trigger. Google Calendar's native ICS subscription only refreshes every 12–24 hours; this script re-syncs as often as every 5 minutes.

## Documents in this directory

| File | What it covers |
| --- | --- |
| [architecture.md](architecture.md) | High-level component map, runtime model, where state lives. |
| [files.md](files.md) | Per-file reference: what each `.gs` file is, what's in it, who calls what. |
| [sync-flow.md](sync-flow.md) | End-to-end walkthrough of a single `startSync()` execution. |
| [timezone-handling.md](timezone-handling.md) | How TZIDs flow from source ICS → Google Calendar, including Windows→IANA mapping. |
| [config-reference.md](config-reference.md) | Every user-tunable variable in `Code.gs` and `filters.gs`. |

For deploying this repo into your Apps Script project, see [tools/clasp/README.md](../tools/clasp/README.md).

## Quick orientation

- **Entry point:** `install()` in [Code.gs](../Code.gs) — registers a `startSync` trigger.
- **Per-run entry point:** `startSync()` in [Code.gs](../Code.gs).
- **All real work:** [Helpers.gs](../Helpers.gs).
- **Bundled ICS parser:** [ical.js.gs](../ical.js.gs) (vendored ICAL.js, ~9.3k lines — do not edit).
- **Timezone data:** [tzid.gs](../tzid.gs) — `tzids` (valid IANA list) + `tzidreplace` (Windows→IANA map).
- **User-defined event filters:** [filters.gs](../filters.gs).
- **GAS manifest:** [appsscript.json](../appsscript.json) — OAuth scopes + advanced services (Calendar v3, Tasks v1).
