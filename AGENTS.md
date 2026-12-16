# AGENTS.md

`wallpaper` is a single-file Perl tool (MS Teams video-call background kept
up to date from the Windows Spotlight feed), shipped as a **native Debian
package** (`3.0 (native)`, `buildsystem=none`, one binary). No tests, no CI,
no linter.

## Layout — house style, do not "fix" it

- The repo holds **only the current version tree**
  `spotlight-wallpaper-<ver>/`. A new release = copy the latest version dir
  forward; after the release commit, delete the previous version dir — old
  versions stay in the git history (0.1/0.2 removed 2026-12-16, TICKET-118).
- Built artifacts at the **repo root** (`.deb`, `.dsc`, `.changes`, source
  tarball) are **committed on purpose**. `*.buildinfo` and the per-version
  debhelper residue (see `.gitignore`) are build junk: never commit them, and
  don't delete the root artifacts as "cleanup".
- `README.md` (root) and the version dir's `README.md` are identical copies;
  the version-side one is installed into the package via
  `debian/spotlight-wallpaper.docs`. Keep them in sync.

## Commands

```sh
cd spotlight-wallpaper-0.3 && dpkg-buildpackage -us -uc    # artifacts land in the repo root
perl -c wallpaper                                          # the only pre-build check; no test suite
wallpaper version && wallpaper status                      # verify the built package
~/bin/publish-local-repo spotlight-wallpaper_<ver>_all.deb # publish to the public apt repo (cord.de)
```

## Releasing — the version lives in 3 places, bump all

1. New version dir `spotlight-wallpaper-<ver>/` copied from the previous one.
2. `debian/changelog` entry (native package: the top entry *is* the version —
   there is no `Version:` field in `debian/control`).
3. `use constant VERSION => '<ver>';` in `wallpaper` — must match the changelog.
Then rebuild and publish.

## Code constraints

- `wallpaper` must stay a **single self-contained Perl file**: core modules
  plus LWP / XML::Simple / HTML::TreeBuilder only — those three are the
  package's `Depends`. Adding any other non-core module requires updating
  `debian/control`. No Python.
- `debian/control`: keep the explicit `dh-sequence-single-binary` and
  `debhelper-compat (= 14)` (comment there explains why), keep
  `buildsystem=none` (no `dh_shlibdeps`, hence no `${misc:Depends}`).
- Exit codes: usage errors = 2 (via `die_usage`), runtime failures = 1 —
  a 0.3 fix, do not regress.
- `wallpaper.1` (man page) must track the commands: doc drift is a known
  failure mode of this package (recurring entries in the changelog).
