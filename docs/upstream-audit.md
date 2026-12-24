# Upstream audit: aaddrick/claude-desktop-debian

- **Reviewed tag:** `v3.3.26+claude19.28495.1`
- **Reviewed SHA:** `6bcaad03207304e882ac9c830d85116259503bed` (the annotated tag resolves to this commit)
- **Date:** 2026-12-17 (full review at `v3.3.18+claude6.28899.2` / `f7dd9c8`, 2026-11-21; see the bump notes below)
- **Scope:** `build.sh` and the `scripts/` files used by `--build rpm` (setup, patches, `packaging/rpm.sh`, launcher, doctor, Cowork fallback daemon). About 16.6k lines. The review searched for network access, privileged writes, and runtime behaviour. It did not trace every line. The patch scripts change minified JavaScript, which can only be fully judged by reading each patch's diff against the bundle.

## Build time (CI only, build job with no secrets)

| What | Where | Notes |
|---|---|---|
| Downloads the official `.deb` | `scripts/setup/official-deb.sh` | Skipped: we pass `--deb` with a file we verified ourselves. |
| May download Node.js | `scripts/setup/dependencies.sh:193-208` | Only if the system Node is older than v22.12. The SHA256 is checked against `SHASUMS256.txt` from the same host (nodejs.org), so this is integrity checking, not a signature. |
| `npm install @electron/asar@4.3.1` | `scripts/setup/dependencies.sh:262`, `scripts/_common.sh:114` | The top-level version is pinned, but there is **no lockfile**, so transitive dependencies resolve at build time. This is the least controlled input: asar repacks the shipped `app.asar`, so its output is signed, even though design D11 keeps the tool itself away from the signing key. `ci/build.sh` limits npm to versions published before the review date (`UPSTREAM_NPM_BEFORE` in `upstream.env`, exported as `npm_config_before`) and turns off install scripts (`npm_config_ignore_scripts`). |
| May `dnf install` missing build tools as root | `scripts/setup/dependencies.sh:57+` | A no-op if the workflow preinstalls the tools. Only the throwaway container is affected. |
| Writes | build work dir, `rpmbuild` topdir | Nothing else outside the checkout was found. |

## What ends up in the RPM

- `/usr/lib/claude-desktop-unofficial/`: Anthropic's `usr/lib/claude-desktop` tree, with **`app.asar` patched**. It also contains `launcher-common.sh` and `doctor.sh`. (Upstream also stages `resources/cowork-vm-service.js`, but only with `patch_cowork_bwrap`, which we skip.)
- `/usr/bin/claude-desktop-unofficial` (launcher), the `.desktop` file, AppStream metainfo, and icons.
- `chrome-sandbox` set to mode **4755 (setuid root)**. The official `.deb` ships the same bit; upstream restores it because its extraction strips it.
- `AutoReqProv: no`. Its only `Requires` is `diffutils` (since v3.3.25, for `cmp` in the launcher); every other runtime dependency comes from our companion package.

### Active patches (`scripts/patches/app-asar.sh:61`)
`patch_quick_window`, `patch_virtiofsd_probe`, `patch_cowork_firmware_probe`, `patch_cowork_bwrap`, `patch_tray_icon_env_override`, `patch_terminal_da_reply`. Each fails the build if it changes no bytes (no silent skips). We skip `patch_cowork_bwrap` (see "Skipped patches at this pin").

### Root scriptlets on the desktop
- `%post`: runs `update-desktop-database`. If none of the Debian-layout OVMF paths exist, it symlinks a matching edk2/qemu firmware pair into `/usr/share/OVMF/`. It removes a stale link of its own from older versions.
- `%postun` (erase only): removes only symlinks that no package owns and that point into `/usr/share/edk2` or `/usr/share/qemu`.

## Runtime behaviour of upstream code on the desktop

- **Launcher** (`launcher-common.sh`): makes no network calls. It writes:
  - logs and backups of `~/.config/Claude` JSON stores (five rotated copies) to `~/.cache/claude-desktop-debian/`;
  - a qemu shim under that cache directory, and a temporary fifo under `$TMPDIR`.
  It also repairs autostart and file-manager `.desktop` entries and the portal app-id entry in the user's directories, and kills stale or orphaned Claude helper and Cowork-daemon processes.
- **Chromium sandbox:** on Wayland the launcher passes `--no-sandbox` to `deb`/`rpm` builds (`launcher-common.sh:438-452`) for an Ubuntu AppArmor issue Fedora doesn't have. Our companion package sets `CLAUDE_FORCE_SANDBOX=1` through `/usr/lib/environment.d/60-claude-desktop-fedora.conf` so the sandbox stays on, without patching upstream (`openspec/changes/archive/2026-11-22-add-rpm-pipeline/proposal.md:35`). Checked on Fedora 44 KDE Wayland with the variable set from a terminal: no `--no-sandbox`, and renderers run in their own network namespace.
- **Doctor** (`--doctor`): one optional `curl` to Anthropic's APT `Packages` index to check for version drift.
- **Cowork fallback daemon** (`cowork-vm-service.js`): a Unix-socket server that spawns bwrap/qemu/virtiofsd. Not shipped, because we skip `patch_cowork_bwrap`.

## Beyond the documented patches

Found: the launcher's config-backup, desktop-entry repair, and process-cleanup behaviour, and the setuid sandbox bit. All are documented in upstream's own docs and comments, and none touch the network. Not found: telemetry, update checks other than doctor's, or writes outside the user's home, `$TMPDIR`, and the firmware symlinks.

## Verdict

Acceptable to pin. Bump the pin only after reviewing `git diff <old>..<new> -- build.sh scripts/` (see `docs/pin-bump.md`).

## Bump notes

### `v3.3.25` → `v3.3.26` (2026-12-17)

Reviewed `git diff 219aa62..6bcaad0 -- build.sh scripts/`. No new network access, downloads or root scriptlets; `active_patches` and `packaging/rpm.sh` are unchanged.

- `cowork-bwrap.sh`: the C1 anchor admits the `=new AbortController` default that 19.28495.1 gave the download function's second parameter. The default is spelled out as a literal, so another new parameter shape still stops the build. Its absence failed our builds from Dec 16 (#50, upstream #1021).
- `quick-window.sh`: stricter. It counts patched and unpatched `hide()` sites and fails unless there is exactly one, so a half-patched bundle no longer reports "already patched".
- `launcher-common.sh`: the file-manager icon compare checks for `cmp` first (no-op for us, since the RPM requires `diffutils`), plus comment fixes. No network access.
- `official-deb.sh`: upstream's own `.deb` pin (unused here).

### `v3.3.23` → `v3.3.25` (2026-12-13)

Reviewed `git diff 5f30dbb..219aa62 -- build.sh scripts/`. No new network access, downloads or root scriptlets; `active_patches` is unchanged.

- `cowork-bwrap.sh`: the C1 anchor admits the optional third parameter (`r={}`) that 19.9903.0 added to the download function. Its absence failed our builds from Dec 11 (#45, upstream #1015).
- `quick-window.sh`: the `show()` half is retired, because since 18.35363.2 the app shows the main window unconditionally on send. Only the KDE-gated `blur()` before `hide()` remains, so the `show() pattern not found` warning is gone.
- `packaging/rpm.sh`: `Requires: diffutils` (the launcher's backup rotation uses `cmp`). A dependency only, no scriptlet change.
- `launcher-common.sh`: ASCII-only lowercasing for desktop-name checks (Turkish/Azeri locales), and a bash fallback when `cmp` is missing. No network access; no change in behaviour where `cmp` exists.
- `_common.sh`, `detect-host.sh`: the same ASCII lowercasing for build arguments. `tray-icon-selection.sh`: comments only. `official-deb.sh`: upstream's own `.deb` pin (unused here).

### `v3.3.21` → `v3.3.23` (2026-12-09)

Reviewed `git diff f043c9b..5f30dbb -- build.sh scripts/`. No new network access, downloads or root scriptlets.

- `patch_org_plugins_path` is retired: Claude Desktop 18.35363.2 ships its own Linux path, `/etc/claude-desktop/org-plugins`, so the patch changed nothing and tripped the no-op check (our #41, upstream #1002). `org-plugins.sh` is deleted and the patch leaves `active_patches`.
- `launcher-common.sh`: security fix GHSA-v8w2-684j-rjqh. `launcher.log` used to keep the token of the email sign-in link (`claude://…/magic-link?…#<token>`); the launcher now redacts the query and fragment of every `claude://` URL, case-insensitively. Logs written before this bump may still hold such tokens.
- `doctor.sh`: warns about plugins left in the old `/etc/claude/org-plugins` and says to move them to `/etc/claude-desktop/org-plugins` (reads files only).
- `official-deb.sh`: upstream's own `.deb` pin moved to 18.35363.2 (unused here; we pass `--deb`).
- Still open upstream: `patch_quick_window` logs `show() pattern not found` on 18.35363.2. Its blur() half applies and the no-op check passes, so the build goes on; part of the KDE focus fix no longer applies.

### `v3.3.18` → `v3.3.21` (2026-12-02)

Reviewed `git diff f7dd9c8..f043c9b -- build.sh scripts/`. No new network access, downloads, root scriptlets or launcher changes; `active_patches` is unchanged.

- `tray-icon-selection.sh`: the anchor now matches 6.28899's helper (`theme.shouldUseDarkColors` instead of `<electron>.nativeTheme...`), so `patch_tray_icon_env_override` builds again and leaves the skip list.
- `cowork-firmware-probe.sh`: also probes openSUSE's `/usr/share/qemu/ovmf-x86_64-4m-code.bin` and adds a `-code.bin`→`-vars.bin` VARS derivation. Fedora resolves through the existing paths, so no change here.
- `doctor.sh`: new desktop-entry check for Homebrew installs (reads files only) and the openSUSE firmware path.
- `official-deb.sh`: upstream's own `.deb` pin moved to 6.28899.6 (unused here; we pass `--deb`).
- Not in our build: metainfo wording, `scripts/repo/` (upstream's apt repo tooling), a Cowork test.

## Skipped patches at this pin

- `patch_cowork_bwrap`, **permanently** (#56, decided 2026-12-24; revisit in #57). It adds an opt-in bubblewrap backend for Cowork, active only when launched with `COWORK_VM_BACKEND=bwrap`, for hosts without `/dev/kvm` or `/dev/vhost-vsock`. Normal Cowork (KVM) doesn't use it, and the backend's daemon needs a system Node.js, which these packages never pull in. Its anchors broke our builds three times (#45, #50, #55). Without it, `COWORK_VM_BACKEND=bwrap` does nothing and Cowork runs the official KVM path. The build stages `resources/cowork-vm-service.js` only when this patch is active, so the daemon isn't in our RPM.
