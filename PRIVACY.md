# NanoOpt Privacy Policy

**Effective date:** 30 December 2026
**Publisher:** Muhammad Muneeb Shahzad (MuneebShahxad)
**Contact:** moneebshahxad@gmail.com
**Product:** NanoOpt — PC Optimizer for Windows 10/11
**Source code:** https://github.com/muneebshahxad/NanoOpt

NanoOpt is a portable, local Windows utility. It does not require an account,
does not include advertising or analytics SDKs, and does not send your activity
logs, settings, or device information to the publisher.

## 1. Data stored only on your device

NanoOpt creates the following files in the same folder as the NanoOpt
executable. They stay on your device unless you choose to share them yourself.

| File | What it contains | Why |
|---|---|---|
| `settings.json` | Your NanoOpt preferences: theme, auto RAM-optimise on/off and threshold, cooldown, polling interval, notifications on/off, auto-start on/off, process and directory whitelists, Game Mode on/off, browser-cache and media-cache cleaning on/off, show-logs on/off | So the app remembers how you configured it |
| `watch_list.json` | The game process names you entered for Game Mode detection | So Game Mode can recognise when one of your games is running |
| `nanoopt_activity.log` (plus up to 3 rotated backups, 2 MB each) | Timestamped records of NanoOpt's own actions: event type (for example RAM purge or junk clean), megabytes freed, number of processes/items affected, number skipped, and a short details field | So you can review what NanoOpt did, in the in-app terminal and log |
| CSV file you export | The same activity-log fields (Timestamp, Event, Freed_MB, Count, Skipped, Details), written only to a location you pick in the save dialog | So you can keep or share a copy if you choose to |

NanoOpt does not upload any of these files. There is no cloud sync and no
publisher server receiving them.

## 2. Process and system monitoring (local only)

To do its job, NanoOpt reads information about your running system, on your
device only:

- **RAM / CPU metrics** are polled locally (by default about once per second)
  to show usage and, if you enabled it, to trigger automatic RAM optimisation
  at your chosen threshold.
- **Process names** are enumerated locally when you run Boost RAM, so working
  sets can be trimmed while whitelisted processes are skipped.
- **Game detection:** if you enable Game Mode, NanoOpt checks the names of
  running processes every 5 seconds against the game names in your own
  `watch_list.json`. A match is handled locally (for example, applying Game
  Mode settings). Process names are not transmitted anywhere.
- **Junk cleaning** scans the temporary/cache locations described in the
  product documentation and deletes matching junk files, skipping locked
  files. NanoOpt never cleans your Downloads folder or the Recycle Bin.

This monitoring information is used in memory for the feature you enabled.
Apart from the activity log described in section 1, it is not recorded, and
it is never sent to the publisher or to any third party.

## 3. Network requests

NanoOpt makes only the following network requests:

1. **Update check:** about 3 seconds after startup, NanoOpt sends a single
   HTTPS GET request to the public GitHub Releases API
   (`api.github.com/repos/muneebshahxad/NanoOpt/releases/latest`) to see
   whether a newer version exists. The request contains no account, no
   settings, no activity log, and no device identifier added by NanoOpt.
   Like any HTTPS request, GitHub receives the standard connection
   information (such as your IP address and the request headers your system
   sends) and handles it under GitHub's own privacy policy. Updates are
   never forced: if a newer version exists, you choose whether to download
   it, and choosing "Later" downloads nothing.
2. **Update download:** only if you accept an offered update, NanoOpt
   downloads the new executable from GitHub Releases over HTTPS.

NanoOpt has no other network activity: no telemetry, no analytics, no crash
reporting upload, no advertising requests, and no transmission of personal
information to the publisher.

## 4. What NanoOpt does not collect

- No name, email address, account, or login
- No location data
- No browsing history, documents, photos, or file contents
- No keystrokes, screenshots, microphone, or camera data
- No advertising identifiers
- No health or financial information

## 5. Retention and deletion

- `settings.json` and `watch_list.json` remain until you edit or delete them.
  Deleting them resets NanoOpt to its defaults.
- `nanoopt_activity.log` rotates automatically: at most the current log plus
  3 backups of 2 MB each are kept, and older records are overwritten.
- You can delete any of these files at any time while NanoOpt is closed.
  Deleting the NanoOpt folder removes the app and all of its local data.
- Because NanoOpt does not transmit this data, there is no publisher-side
  copy to request deletion of.

## 6. Sharing

NanoOpt does not sell, share, or publish your personal information. Data
leaves your device only if you export a CSV, share a log file yourself, or
make the GitHub update requests described in section 3.

## 7. Children

NanoOpt is a general-purpose system utility and is not directed at children.

## 8. Changes to this policy

If NanoOpt's data practices change, this policy will be updated at the same
public URL and the effective date above will change.

## 9. Contact

Questions about this policy: **moneebshahxad@gmail.com**
