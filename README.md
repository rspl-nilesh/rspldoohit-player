# Doohit Player — Release Content

This repo hosts versioned content releases for the Doohit Player. The player
polls a single root **manifest.json**, which always points at the *current*
content package and schedule. Each release's actual files live in their own
version folder, served straight from this public repo via GitHub's raw
content URLs.

## Layout

```
/
├── manifest.json     # Live manifest. Rewritten in place to point at whichever release is current.
├── V1.0/
│   ├── doohit-content.zip   # Content package (media, vast, html) for this release
│   └── schedule.json        # Playback schedule for this release
├── V1.1/
│   └── schedule.json        # Schedule-only release — reuses V1.0's package
├── V1.2/
│   ├── manifest.json        # Draft manifest for the in-progress release (see below)
│   └── schedule.json
└── V1.3/
    ├── doohit-content.zip
    └── schedule.json
```

- **File names inside a version folder are fixed**: always `doohit-content.zip`
  and `schedule.json`. The version lives in the **folder name**, not the file
  name — nothing inside `V1.0/` is ever renamed to `doohit-content-v1.zip` or
  `schedule1.0.json`.
- **A release doesn't have to touch both files.** `V1.1/` only contains a new
  `schedule.json` — that was a schedule-only change, and the player keeps
  using the package zip from the last version that shipped one (`V1.0/`).
- **`V{major}.{minor}/`** — one folder per release, in upload order
  (`V1.0`, `V1.1`, `V1.2`, `V1.3`, ...). Old folders are never deleted; they
  stay as history and rollback points.

## Root manifest.json vs. per-folder manifest.json

- **`/manifest.json`** (repo root) is the only file the player actually
  polls. It is the single live pointer to whatever release is currently
  published, and gets overwritten in place on every promotion.
- **`V{x.y}/manifest.json`** (e.g. `V1.2/manifest.json`) is an optional
  **draft** copy, staged inside the release folder while that release is
  being prepared/tested. It is not fetched by the player. Once the release
  is ready to go live, its contents (with real sizes/checksums/URLs filled
  in) get copied over the root `manifest.json`.

## manifest.json fields

```json
{
  "manifestVersion": 1,
  "checkIntervalSec": 300,
  "package": {
    "version": 1,
    "file": "doohit-content.zip",
    "url": "https://raw.githubusercontent.com/rspl-nilesh/rspldoohit-player/main/V1.0/doohit-content.zip",
    "size": 34064291,
    "sha256": "efbd52dd739b0093a83db6d0da47dc9cc92de4747a4c5121d68fbdebc2c7222d",
    "scheduleVersion": 1
  },
  "schedule": {
    "version": 1,
    "file": "schedule.json",
    "url": "https://raw.githubusercontent.com/rspl-nilesh/rspldoohit-player/main/V1.0/schedule.json",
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
| `url` | Direct `raw.githubusercontent.com` URL the player fetches. **Must point at the exact `V*/` folder holding that release's file.** |
| `size` | File size in bytes. |
| `sha256` | SHA-256 checksum, used by the player to verify the download. |
| `publishedAt` | UTC timestamp (ISO 8601) of when this manifest was published. |
| `notes` | Free-text changelog entry for this release. |

## Hosting on GitHub

This repo (`rspl-nilesh/rspldoohit-player`) is **public**, so content is
served directly from it — no auth/token needed, any player anywhere can fetch
the raw URLs:

```
https://raw.githubusercontent.com/rspl-nilesh/rspldoohit-player/main/V1.0/doohit-content.zip
https://raw.githubusercontent.com/rspl-nilesh/rspldoohit-player/main/V1.0/schedule.json
```

These are exactly the URLs that go into `manifest.json.package.url` and
`manifest.json.schedule.url`.

## How the player uses this

The player polls the root `manifest.json` every `checkIntervalSec` seconds
and compares `package.version` / `schedule.version` against what it last
downloaded:

- If `schedule.version` is newer, it fetches `schedule.url`, verifies against
  `schedule.sha256`/`size`, and switches to the new schedule.
- If `package.version` is newer, it fetches `package.url` (the content zip),
  verifies it, and extracts it before switching playback over to it.

## Publishing a new release

1. Create the next version folder, e.g. `V1.4/`.
2. Drop in whichever files changed, using the fixed names
   `doohit-content.zip` and/or `schedule.json`. (Skip the zip entirely for a
   schedule-only release, as `V1.1/` does.)
3. Compute size and checksum for each new/changed file:
   ```bash
   shasum -a 256 V1.4/doohit-content.zip
   stat -f%z V1.4/doohit-content.zip   # size in bytes (macOS)
   ```
4. (Optional but recommended) Stage a draft `V1.4/manifest.json` with the
   real GitHub raw URLs, sizes, and checksums filled in, and sanity-check it
   before going live — this is the pattern used in `V1.2/manifest.json`.
5. Promote: copy the finished draft's contents into the root `manifest.json`
   (or edit the root manifest directly if you skipped step 4):
   - Bump `package.version` and/or `schedule.version` as appropriate.
   - Update `file`, `url`, `size`, `sha256` for whichever artifact(s) changed.
   - Update `package.scheduleVersion` if the package now targets a new schedule.
   - Set `publishedAt` to the current UTC timestamp.
   - Update `notes` with a short description of the change.
6. Commit and push. Players pick up the change on their next
   `checkIntervalSec` poll of the root `manifest.json`.

Old `V*` folders are kept for history/rollback — the root `manifest.json`
only ever points at the current release, but previous releases remain
fetchable by URL if needed.
