# spotlight-wallpaper

Keep the video-call background selected in **MS Teams (new Teams)** up to
date: a single-file Perl tool packaged as a native Debian package.

The tool manages one registered Teams background **slot** — a
`<uuid>.jpeg` pair in the Windows-side Teams background upload directory.
`wallpaper set` / `wallpaper next` overwrite that pair **in place**, so
the background you already picked in the Teams UI silently changes to the
new image. No re-selection needed after the one-time setup.

- **Feed rotation**: `wallpaper fetch` downloads landscape images from
  the [Windows Spotlight](https://windows10spotlight.com) RSS feed into a
  local collection (capped, oldest pruned); `wallpaper next` rotates a
  random image into the slot.
- **Custom wallpapers**: `wallpaper set <file|url>` applies your own image
  (pinned against rotation until `wallpaper unpin`).
- **Scheduling**: two alternative backends for the same two jobs
  (hourly rotation, daily fetch):
  - `wallpaper cron install` — managed user-crontab entries (marker,
    idempotent, legacy-line aware). No catch-up: a run missed while the
    machine is off is skipped.
  - `wallpaper timer install` — systemd **user timers** with
    `Persistent=true`: a run missed while the machine is off fires once
    at the next boot (after the user systemd manager is up).
  Run only one of them; the status commands warn when both are active.

## Install

```sh
# public local apt repo (see the repo README in the apt root)
apt install spotlight-wallpaper
```

Requires: `perl` + `libwww-perl` + `libxml-simple-perl` +
`libhtml-tree-perl` (all Debian packages); `imagemagick`
recommended for the 280×158 thumb (the tool degrades gracefully without
it).

## One-time setup (the slot)

```sh
wallpaper fetch          # fill the collection (optional but recommended)
wallpaper slot new "Spotlight"
```

With an empty collection (and no usable existing upload), `slot new`
generates a simple gradient placeholder so the slot can be registered
anyway; the next rotation replaces it.

Then **once**: open Teams → camera/video settings → **Backgrounds** and
pick the newly added image. The slot GUID is recorded in
`~/.config/spotlight-wallpaper/config.json` automatically.

If you prefer an already-existing upload: `wallpaper slot` lists the
candidate GUIDs, then `wallpaper slot <guid>`.

## Daily use

```sh
wallpaper                # show the current caption
wallpaper next           # rotate a random feed image (skip while pinned)
wallpaper set ~/pics/xy.jpg --caption "My picture"
wallpaper set https://example.com/pic.jpg
wallpaper unpin          # resume rotation
wallpaper status         # config, Teams paths, slot, pin, collection, cron
wallpaper cron install   # hourly next + daily 09:00 fetch (user crontab)
wallpaper cron remove
wallpaper timer install  # alternative scheduler: systemd user timers
wallpaper timer status   #        (Persistent=true catch-up after downtime)
```

## Configuration

`~/.config/spotlight-wallpaper/config.json` (mode 0600); every key is
overridable via an environment variable:

| key               | default                                             | env var               |
|-------------------|-----------------------------------------------------|-----------------------|
| `windows_root`    | auto: `/mnt/c`, then `/media/sf_C_DRIVE`            | `SWP_WINDOWS_ROOT`    |
| `windows_user`    | auto: single real profile under `<root>/Users`      | `SWP_WINDOWS_USER`    |
| `teams_uploads_dir` | auto: `<root>/Users/<user>/AppData/Local/Packages/MSTeams_8wekyb3d8bbwe/LocalCache/Microsoft/MSTeams/Backgrounds/Uploads` | `SWP_TEAMS_UPLOADS_DIR` |
| `background_id`   | unset (set via `wallpaper slot …`)                  | `SWP_BACKGROUND_ID`   |
| `feed_url`        | `https://windows10spotlight.com/feed`               | `SWP_FEED_URL`        |
| `collection_dir`  | `~/.local/share/spotlight-wallpaper`                | `SWP_COLLECTION_DIR`  |
| `max_collection`  | `100`                                               | `SWP_MAX_COLLECTION`  |
| `thumb_width`     | `280`                                               | `SWP_THUMB_W`         |
| `thumb_height`    | `158`                                               | `SWP_THUMB_H`         |

State lives in `~/.local/state/spotlight-wallpaper/` (current wallpaper,
pin, schedule log `wallpaper.log` for both scheduler backends). The timer
backend additionally installs units under
`~/.config/systemd/user/` (see `wallpaper timer`).

## Build

Native Debian package (`3.0 (native)`, one binary, `buildsystem=none`):

```sh
cd spotlight-wallpaper-<version>   # the current version tree
dpkg-buildpackage -us -uc
# artifacts (spotlight-wallpaper_<version>_all.deb, .dsc, .changes,
# source tarball) are written to the repository root
```

Layout: `spotlight-wallpaper-<version>/` holds the script, the man page
and `debian/` (house style: one version directory per release, built
artifacts at the repo root).

## Notes

- Only **new Teams** (`MSTeams_8wekyb3d8bbwe`) is targeted; the Teams
  Classic directories are not used.
- The caption `.txt` sidecar next to the slot is written by the tool (for
  `wallpaper`'s caption display and for Explorer); new Teams keeps the
  background *name* in its own local state and does not read the sidecar.
- Bash completion is installed at
  `/usr/share/bash-completion/completions/wallpaper` (needs
  `bash-completion`): subcommands, the `slot`/`cron`/`timer` sub-actions and
  the `set`/`next` options.
- This is a local maintenance package: provided without any guarantees
  or support (MIT).
