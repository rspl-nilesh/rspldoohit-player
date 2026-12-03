# Doohit Player — Release Content

This repo/folder hosts versioned content releases for the Doohit Player. The
player polls a single root **manifest.json**, which always points at the
*current* content package and schedule. Each release's actual files live in
their own version folder.

## Layout

```
/
├── manifest.json          # Always at root. Rewritten in place on every release.
├── V1.0/
│   ├── doohit-content-v1.zip   # Content package (media, vast, html) for v1.0
│   └── schedule1.0.json        # Playback schedule for v1.0
├── V1.1/
│   ├── doohit-content-v1.1.zip
│   └── schedule1.1.json
└── ...
```

- **manifest.json** — single file, lives only at the repo root, never
  versioned or duplicated into a `V*` folder. On every release its contents
  are overwritten to describe the new package + schedule.
- **`V{major}.{minor}/`** — one folder per release. Folder name matches the
  schedule version (`V1.0`, `V1.1`, `V2.0`, ...).
- **content zip** — the media/VAST/HTML package for that release. The file
  name is not fixed (e.g. `doohit-content-v1.zip`, `doohit-content-v1.1.zip`)
  — whatever it's called, `manifest.json.package.file` and `.url` must match it.
- **schedule JSON** — incremental per release: `schedule1.0.json`,
  `schedule1.1.json`, `schedule2.0.json`, etc. Same rule: `manifest.json.schedule.file`
  and `.url` must point at the exact file for that release.

## manifest.json fields

```json
{
  "manifestVersion": 1,
  "checkIntervalSec": 300,
  "package": {
    "version": 1,
    "file": "doohit-content-v1.zip",
    "url": "<raw URL to the zip for this release>",
    "size": 34064291,
    "sha256": "<sha256 of the zip>",
    "scheduleVersion": 1
  },
  "schedule": {
    "version": 1,
    "file": "schedule-v1.json",
    "url": "<raw URL to the schedule json for this release>",
    "size": 1287,
    "sha256": "<sha256 of the schedule json>"
  },
  "publishedAt": "2026-12-03T07:16:39Z",
  "notes": "Human-readable summary of what changed in this release"
}
```

| Field | Meaning |
|---|---|
| `manifestVersion` | Schema version of this manifest file itself. Only bump if the manifest's own shape changes. |
| `checkIntervalSec` | How often (seconds) the player re-fetches `manifest.json` to check for updates. |
| `package.version` / `schedule.version` | Monotonically increasing release counters — bump on every release that changes that artifact. |
| `package.scheduleVersion` | Which schedule version this content package was built/tested against. |
| `file` | File name only, as it appears in the `V*` folder — informational, the player fetches from `url`. |
| `url` | Direct download link the player fetches to pull the file. **Must always match the real location of that release's file.** |
| `size` | File size in bytes. |
| `sha256` | SHA-256 checksum, used by the player to verify the download. |
| `publishedAt` | UTC timestamp (ISO 8601) of when this manifest was published. |
| `notes` | Free-text changelog entry for this release. |

## Hosting on GitHub

This repo is **public**, so content is hosted directly in it rather than
Dropbox — no auth/token needed, any player anywhere can fetch the raw URLs.
Use GitHub's raw content URL for each file, e.g.:

```
https://raw.githubusercontent.com/<org>/<repo>/<branch>/V1.0/doohit-content-v1.zip
https://raw.githubusercontent.com/<org>/<repo>/<branch>/V1.0/schedule1.0.json
```

(`<branch>` is typically `main`.) These are the URLs that go into
`manifest.json.package.url` and `manifest.json.schedule.url`.

## How the player uses this

The player polls the root `manifest.json` every `checkIntervalSec` seconds.
On each poll it compares `package.version` / `schedule.version` against what
it last downloaded:

- If `schedule.version` is newer, it fetches `schedule.url`, verifies against
  `schedule.sha256`/`size`, and switches to the new schedule.
- If `package.version` is newer, it fetches `package.url` (the content zip),
  verifies it, and extracts it before switching playback over to it.

Because `manifest.json` is the only moving, well-known URL, old `V*` folders
can be left in place indefinitely for history/rollback — the player never
looks at them unless a manifest explicitly points back at one.

## Publishing a new release

1. Create the next version folder, e.g. `V1.1/`.
2. Drop in the new content zip (any file name) and the new
   `schedule1.1.json`.
3. Compute size and checksum for each new file:
   ```bash
   shasum -a 256 V1.1/doohit-content-v1.1.zip
   stat -f%z V1.1/doohit-content-v1.1.zip   # size in bytes (macOS)
   ```
4. Update the root `manifest.json`:
   - Bump `package.version` and/or `schedule.version` as appropriate.
   - Update `file`, `url`, `size`, `sha256` for whichever artifact(s) changed.
   - Update `package.scheduleVersion` if the package now targets a new schedule.
   - Set `publishedAt` to the current UTC timestamp.
   - Update `notes` with a short description of the change.
5. Commit and push. Players will pick up the change on their next
   `checkIntervalSec` poll of `manifest.json`.

Old `V*` folders are kept for history/rollback — `manifest.json` only ever
points at the current release, but previous releases remain fetchable by URL
if needed.
