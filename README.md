# Doohit Player — Release Content

This repo hosts the live **manifest.json** for the Doohit Player. The player
polls this single file to know which content package and schedule are
currently published. The manifest doesn't point back into this repo — it
points at the package/schedule files wherever they're actually hosted (for
example, direct-download Dropbox links), so the repo itself holds no version
folders or content files right now.

## Layout

```
/
└── manifest.json     # Live manifest. Rewritten in place to point at whichever release is current.
```

- **`manifest.json`** is the only file the player fetches. Everything it
  needs — package URL, schedule URL, versions, checksums — lives inside it.
- Earlier releases of this repo kept each release's `doohit-content.zip` /
  `schedule.json` in its own `V{major}.{minor}/` folder and served them via
  GitHub raw URLs. Those folders have since been removed; content is now
  hosted externally and `manifest.json` is updated to point at it directly.

## manifest.json fields

```json
{
  "manifestVersion": 1,
  "checkIntervalSec": 300,
  "package": {
    "version": 1,
    "file": "doohit-content.zip",
    "url": "https://dl.dropboxusercontent.com/scl/fi/.../doohit-content.zip?...&dl=1",
    "size": 34064291,
    "sha256": "efbd52dd739b0093a83db6d0da47dc9cc92de4747a4c5121d68fbdebc2c7222d",
    "scheduleVersion": 1
  },
  "schedule": {
    "version": 1,
    "file": "schedule.json",
    "url": "https://dl.dropboxusercontent.com/scl/fi/.../schedule.json?...&dl=1",
    "size": 1287,
    "sha256": "1475c78fda685fcfda9c48883b516edeaed80db16b1e2df33c697801b2a0762f"
  },
  "publishedAt": "2026-12-03T07:16:39Z",
  "notes": "Human-readable summary of what changed in this release"
}
```

| Field | Meaning |
|---|---|
| `manifestVersion` | Schema version of this manifest file itself. Only bump if the manifest's own shape changes. |
| `checkIntervalSec` | How often (seconds) the player re-fetches `manifest.json` to check for updates (currently `300`). |
| `package.version` / `schedule.version` | Monotonically increasing release counters. They advance independently — a schedule-only release bumps `schedule.version` without touching `package.version`. |
| `package.scheduleVersion` | Which schedule version this content package was built/tested against. |
| `file` | File name only (`doohit-content.zip` / `schedule.json`) — informational, the player fetches from `url`. |
| `url` | Direct download URL the player fetches. Currently a Dropbox direct-download link (`dl=1`); any directly fetchable URL works. |
| `size` | File size in bytes. |
| `sha256` | SHA-256 checksum, used by the player to verify the download. |
| `publishedAt` | UTC timestamp (ISO 8601) of when this manifest was published. |
| `notes` | Free-text changelog entry for this release. |

## Hosting

This repo (`rspl-nilesh/rspldoohit-player`) is **public**, so `manifest.json`
itself is reachable with no auth/token needed:

```
https://raw.githubusercontent.com/rspl-nilesh/rspldoohit-player/main/manifest.json
```

The package and schedule files it points to are currently hosted on
Dropbox as direct-download links (`dl.dropboxusercontent.com/...&dl=1`),
not in this repo. Any player anywhere only needs the manifest URL above —
it follows `package.url` / `schedule.url` from there.

## How the player uses this

The player polls `manifest.json` every `checkIntervalSec` seconds and
compares `package.version` / `schedule.version` against what it last
downloaded:

- If `schedule.version` is newer, it fetches `schedule.url`, verifies against
  `schedule.sha256`/`size`, and switches to the new schedule.
- If `package.version` is newer, it fetches `package.url` (the content zip),
  verifies it, and extracts it before switching playback over to it.

## Publishing a new release

1. Upload whichever files changed (`doohit-content.zip` and/or
   `schedule.json`) to wherever they're hosted, and get a direct-download
   URL for each. (Skip the zip for a schedule-only release — the player
   keeps using the package from the last release that shipped one.)
2. Compute size and checksum for each new/changed file:
   ```bash
   shasum -a 256 doohit-content.zip
   stat -f%z doohit-content.zip   # size in bytes (macOS)
   ```
3. Edit the root `manifest.json`:
   - Bump `package.version` and/or `schedule.version` as appropriate.
   - Update `file`, `url`, `size`, `sha256` for whichever artifact(s) changed.
   - Update `package.scheduleVersion` if the package now targets a new schedule.
   - Set `publishedAt` to the current UTC timestamp.
   - Update `notes` with a short description of the change.
4. Commit and push. Players pick up the change on their next
   `checkIntervalSec` poll of `manifest.json`.
