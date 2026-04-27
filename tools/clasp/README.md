# clasp setup — push this repo into your Apps Script project

[clasp](https://github.com/google/clasp) is Google's CLI for Apps Script. It syncs `.gs` / `appsscript.json` files between this local repo and your Apps Script project, so you can edit in your real editor and version-control via Git instead of clicking around in the GAS web editor.

This directory ships:

| File | Purpose |
| --- | --- |
| `README.md` | This guide. |
| `clasp.json.template` | Template you copy to repo root as `.clasp.json`. |
| `claspignore.template` | Optional `.claspignore` template (not required — clasp's defaults already exclude non-source files). |

> `.clasp.json` lives at **repo root**, not in this directory — clasp looks for it in the cwd you run it from. Same for `.claspignore`.

---

## Prerequisites

- **Node.js** (any LTS). Check: `node -v`. Install from [nodejs.org](https://nodejs.org) if missing.
- A Google account that owns the Apps Script copy of GAS-ICS-Sync you set up via the [README install link](../../README.md).

---

## One-time setup

```bash
# 1. Install clasp globally
npm install -g @google/clasp

# 2. Enable the Apps Script API for your account.
#    Open this URL in a browser and flip the toggle to "On":
#    https://script.google.com/home/usersettings
#    (You will get cryptic errors from clasp if you skip this.)

# 3. Log in (opens a browser tab to authenticate)
clasp login
```

`clasp login` writes credentials to `~/.clasprc.json`. Don't commit that file — it's already covered by [`.gitignore`](../../.gitignore).

---

## Connect this local repo to your Apps Script project

You need the **Script ID** of your existing copy:

1. Open your script copy in the Apps Script editor.
2. Click ⚙ ("Project Settings") in the left rail.
3. Copy the "Script ID" field — a long alphanumeric string.

Then, from the **repo root** (`C:\Users\ACSoe\source\repos\gas-ics-sync-acs`):

```bash
# Copy the template into place
cp tools/clasp/clasp.json.template .clasp.json

# Edit .clasp.json and replace <SCRIPT_ID> with the value you copied
# (any text editor; or use a one-liner with sed if you prefer)
```

`.clasp.json` is gitignored — your script ID stays out of version control. (It's not strictly secret, but it's per-deployment.)

Optionally copy the ignore template too:

```bash
cp tools/clasp/claspignore.template .claspignore
```

This is optional — clasp's default filter already pushes only `*.gs`, `*.html`, and `appsscript.json`, ignoring everything else. The template makes the exclusions explicit (and excludes any future `*.test.gs` etc.).

### Verify the connection

```bash
clasp status
```

This should list the files clasp would push. Expect: `Code.gs`, `Helpers.gs`, `filters.gs`, `tzid.gs`, `ical.js.gs`, `appsscript.json`. **Not** `docs/*.md`, `tools/**`, `LICENSE.txt`, `README.md` — those are filtered out.

---

## The everyday loop

```bash
clasp push       # upload local files to the GAS editor
clasp pull       # download from editor (overwrites local — commit before running)
clasp open       # open the script in your default browser
clasp logs       # tail Stackdriver logs from triggered runs
clasp status     # preview what would be pushed
clasp run startSync   # run a function in the cloud (requires extra setup, optional)
```

### Things to know

- **`clasp push` only touches files** — it does not delete installed triggers, the `LastRun` user-property, or any Google Calendar events. Safe to run while sync is active.
- **Local renames orphan editor-side files.** If you rename a `.gs` locally, push creates a new file under the new name and leaves the old one in the editor. Clean up manually in the editor or delete then push.
- **OAuth scope changes require re-authorisation.** If you ever edit `appsscript.json`'s `oauthScopes`, the next `startSync` run will prompt for permission again.
- **`clasp pull` overwrites local without asking.** Always commit (or at least stash) before pulling.

---

## Verifying the timezone fix end-to-end

After your first `clasp push` of this branch:

```bash
clasp push
clasp open
# In the editor: Run > startSync (or use the Run button with "startSync" selected)
clasp logs
```

You should see far fewer `Converting ICS timezone <Win-name> to <IANA>` log lines than before — most TZIDs are now normalised by `normalizeIcsTimezones()` upstream of `validateTimeZone()`. See [docs/timezone-handling.md](../../docs/timezone-handling.md) for the pipeline.

Open Google Calendar and pick a previously-affected event — the wall-clock time should now match the Outlook source.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `User has not enabled the Apps Script API` | Step 2 of one-time setup skipped. | Visit <https://script.google.com/home/usersettings>, toggle on, retry. |
| `clasp push` reports "no files to push" | `appsscript.json` missing or `.clasp.json` `rootDir` wrong. | Confirm `.clasp.json` says `"rootDir": "."` and you're in repo root. |
| Pushed but editor shows old code | Browser cache; OR pushed to wrong script ID. | Hard-refresh the editor; `cat .clasp.json` and verify the script ID matches the one in the editor URL. |
| `clasp login` opens browser but auth fails | Multiple Google accounts logged in. | Use `clasp login --no-localhost` and follow the alternate flow, or sign out of unwanted accounts first. |
| Triggers stopped firing after push | Unrelated to push. | Check Triggers in editor (Edit → Current project's triggers). Run `uninstall` then `install` from the editor to rebuild cleanly. |

---

## See also

- [docs/architecture.md](../../docs/architecture.md) — runtime model
- [docs/timezone-handling.md](../../docs/timezone-handling.md) — what the new `normalizeIcsTimezones()` does
- [clasp official docs](https://github.com/google/clasp#readme)
