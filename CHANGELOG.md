# CHANGELOG

## 2026.12.29

### What Changed
- **A reload no longer leaves a second bar behind.** After Super + Shift + R an old bar could stay under the new one, one more for each reload.

### Technical Details
- `down`: a polybar whose `leftwm-state` helper restarts at the same moment can miss the signal of `pkill`. It now waits up to 1 s and ends what is left.
- `up`: two quick reloads ran it twice at the same time and both started the bars and the volume icon. It writes its pid, and only the newest one starts them.
- Tested in a virtual machine: four slow and four double reloads, two bars after each. The themes of existing users are their own copies and stay as they are.

### Files Modified
- `etc/skel/.config/leftwm/themes/{kiro,candy}/{up,down}`, `CHANGELOG.md`

## 2026.12.28

### What Changed

- **Ctrl + Alt + comma opens Mintstick:** the key was dead, sxhkd wants the word `comma`. New users; goes out with the next build.

### Technical Details

- Same repair as in ohmychadwm (`8be5080`).

### Files Modified

- `etc/skel/.config/leftwm/sxhkd/sxhkdrc`

## 2026.12.26

### Super + Ctrl + Shift + V: Virtual Machine Tweak Tool

- **What Changed:** Super + Ctrl + Shift + V opens the Virtual Machine Tweak Tool (Erik), next to G for the Gaming Tweak Tool, the same key on every Kiro
  desktop. With Virtual Machine Tweak Tool Premium installed it opens Premium.
- **Technical Details:** the key was free here. New users get it; existing users keep their own configuration.
- **Files Modified:** `keybindings.txt`, `sxhkdrc`, `CHANGELOG.md`

## 2026.12.23

### What Changed
- **The volume icon in the tray is now pasystray; volctl and snixembed are gone.** volctl 1.x could only show its icon
  through snixembed, and snixembed crashed after some hours, which took the icon away until the next login.
  Scroll on the icon changes the volume, a right click opens the menu. An existing home folder keeps its old start
  lines: refresh the config with `skell` to get the new icon.

### Technical Details
- The start block waits up to 10 s until PipeWire's default sink is in the sink list. pasystray never repaints its
  icon when it only learns the default sink later, so starting too early left its blue "not connected" logo.
- `run pasystray -S` keeps its own line, so the Startup apps page of the TWM tool Premium can switch it on and off.
- kiro-system-files hides the XDG autostart entry pasystray ships (second icon in XFCE, early start in leftwm).
- The package now depends on `pasystray` and `libpulse` (`pactl`).

### Files Modified
- `etc/skel/.config/leftwm/themes/kiro/up`
- `etc/skel/.config/leftwm/themes/kiro/down`
- `etc/skel/.config/leftwm/themes/candy/up`
- `etc/skel/.config/leftwm/themes/candy/down`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Same form as the `kiro-keybindings` block: an sxhkd entry `super + ctrl + shift + g` right after `super + ctrl + s`. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/leftwm/keybindings.txt`, `etc/skel/.config/leftwm/sxhkd/sxhkdrc`

## 2026.12.18

### What Changed
- No more "Global up script failed: No such file" in the journal at every login. leftwm runs
  `~/.config/leftwm/up` at every start, before the theme's own `up`; Kiro had no such file, so leftwm-worker logged
  an error each time (KiroTux Leftwm test round on picard, 2026-12-18).

- **Reload keeps your wallpaper.** Super+Shift+R (and the reload after a Premium look) put the Kiro picture back
  over the chosen painting until the next login. The kiro theme's `up` now tells a reload from a login: the down link
  in `$XDG_RUNTIME_DIR` still names the theme that ran last; when that is this theme's own `down`, it repaints
  `~/.fehbg` instead of `kiro-wallpaper.jpg`. A login or a switch to the kiro theme still shows the Kiro picture.
- **No more "Could not load theme .../theme.toml: No theme file found"** at login and on every reload: `scripts/wal.sh`
  ran `LoadTheme theme.toml`, which leftwm 0.5 cannot load; `up` loads `theme.ron` right after, as before.
  Files: `etc/skel/.config/leftwm/themes/kiro/up`, `etc/skel/.config/leftwm/themes/kiro/scripts/wal.sh`.
  New users get both; an existing `~/.config/leftwm` keeps its own copy (skel only reaches new users).

### Technical Details
- New `etc/skel/.config/leftwm/up`: an executable `#!/bin/sh` that only exits 0, with a header telling users they
  may put their own start-up commands there. Kiro still starts everything from `themes/current/up`.
- `usr/bin/kiro-leftwm-session` now also passes `.config/leftwm/up` to `kiro-seed-config`, which copies a path only
  when it is missing: users whose `~/.config/leftwm` predates this file get it at their next login, nothing else
  of theirs changes.

### Files Modified
- `etc/skel/.config/leftwm/up` (new), `usr/bin/kiro-leftwm-session`, `CHANGELOG.md`

## 2026.12.11

### What Changed
- Brightness keys use `brightnessctl -c backlight` instead of `xbacklight`, which no Kiro package installs; media keys need `playerctl`. The package recipe now depends on both.

### Technical Details
- `sxhkd/sxhkdrc`: XF86MonBrightnessUp/Down → `brightnessctl -c backlight set +10%` / `10%-`; keybindings.txt names brightnessctl. Recipe: `playerctl`, `brightnessctl` added to depends. Same fix as kiro-awesome (23f0793).

### Files Modified
- `etc/skel/.config/leftwm/sxhkd/sxhkdrc`, `etc/skel/.config/leftwm/keybindings.txt`

## 2026.12.10

### What Changed
- **Ctrl+Alt+H opens the Kiro TWM Tweak Tool** (resolution, wallpaper, and leftwm's theme, gaps and border
  width); `keybindings.txt` lists it. The same change is in the twin kiro-leftwm-nemesis.
- **The installer starts by itself on the live ISO.** A leftwm-only ISO built with KIB has no XFCE to launch
  Calamares, so the live session had nothing to install with. The session now starts it, the same way ohmychadwm
  and kiro-chadwm do.
  The same change is in the twin kiro-leftwm-nemesis, so a later promotion keeps it.

### Technical Details
- Bound in `sxhkd/sxhkdrc` next to archlinux-tweak-tool; Ctrl+Alt+H was free. Users who already have
  `~/.config/leftwm` keep their own sxhkdrc and add the block themselves or start the tool from the menu.
- Right after the polkit agent: `[ -d /run/archiso/bootmnt ] && ! pgrep -x calamares >/dev/null && calamares_polkit -d -style kvantum`.
  The bootmnt folder exists only in the live session, so on an installed system the line does nothing; nothing has
  to remove it after the install. After the polkit agent, because `calamares_polkit` asks for the password through
  pkexec. The `pgrep` guard keeps a reload of the autostart from opening a second installer.
- Existing users keep their own config (skel is copied once): only new users and fresh installs get the line.

### Files Modified
- `etc/skel/.config/leftwm/sxhkd/sxhkdrc`
- `etc/skel/.config/leftwm/keybindings.txt`
- `etc/skel/.config/leftwm/themes/candy/up`
- `etc/skel/.config/leftwm/themes/kiro/up`

## 2026.12.08

### What Changed
- **Own "Kiro Leftwm" login entry.** It creates the config folder at login when it is missing (a desktop installed after the user was made never got it from skel), and the plain upstream entry is hidden by a pacman hook.
- Bars: power icon back, config errors fixed; volume tray icon volctl (with snixembed).
- Per-user theme down link; one reload after the AZERTY rewrite.
- leftwm, polybar and feh are now dependencies, so the login works however the package was installed.

### Technical Details
- Promoted from the testing twin kiro-leftwm-nemesis (9d71255): its tested files copied in, not merged, so the twin's docs and package name stay there.
- Recipe (KIRO-PKG-BUILD-APPS): the `usr/` copy step, the runtime `depends` and the hide step in `readme.install`.
- Tested on the twin on picard and riker (logins as new and existing users, break test, ATT install test 2026-12-08).

### Files Modified
- `etc/skel/.config/leftwm/themes/candy/down`
- `etc/skel/.config/leftwm/themes/candy/polybar/config.ini`
- `etc/skel/.config/leftwm/themes/candy/up`
- `etc/skel/.config/leftwm/themes/kiro/down`
- `etc/skel/.config/leftwm/themes/kiro/polybar/modules.ini`
- `etc/skel/.config/leftwm/themes/kiro/polybar/polybarbottom.config`
- `etc/skel/.config/leftwm/themes/kiro/polybar/polybartop.config`
- `etc/skel/.config/leftwm/themes/kiro/polybar/scripts/rofi/colors.rasi`
- `etc/skel/.config/leftwm/themes/kiro/scripts/pavolume.sh`
- `etc/skel/.config/leftwm/themes/kiro/up`
- `usr/bin/kiro-leftwm-hide-upstream-session`
- `usr/bin/kiro-leftwm-session`
- `usr/share/libalpm/hooks/kiro-leftwm-hide-upstream-session.hook`
- `usr/share/xsessions/kiro-leftwm.desktop`

## 2026.12.06

### Super+M no longer opens lollypop

**What Changed.** Removed the `Super + M` binding that launched lollypop, and its line in the keybindings cheatsheet. The package does not pull in lollypop, so on most installs the key did nothing.

**Technical Details.** Deleted the `#Audio player` block from sxhkdrc and the matching row from keybindings.txt. Super+F9 had already moved from lollypop to virt-manager earlier; this was the last lollypop reference.

**Files Modified.** `etc/skel/.config/leftwm/sxhkd/sxhkdrc`, `etc/skel/.config/leftwm/keybindings.txt`, `CHANGELOG.md`

## 2026.11.28

### Removed unused Starship config

**What Changed.** Removed `usr/share/kiro/starship/starship.toml` from this repo. The package never installed it: the Starship config users get comes from `kiro-starship`. Keeping a second copy here only invited edits that never reach anyone.

**Technical Details.** The PKGBUILD copies only `etc/skel/.config/`, so the `usr/` tree was never packaged. An earlier commit today that added `scan_timeout = 100` to this copy was reverted first. kiro-starship already sets that value.

**Files Modified.** `usr/share/kiro/starship/starship.toml` (deleted), `CHANGELOG.md`

## 2026.10.22

### Power menu key calls kiro-powermenu

**What Changed.** Super+Shift+X now runs `kiro-powermenu` instead of the old name `edu-powermenu`, and the keybindings cheatsheet says so. The package now depends on `kiro-powermenu`, so the menu is always installed with this desktop.

**Technical Details.** Plain rename of the command. `kiro-powermenu` still ships `edu-powermenu` as a second command, so configs users already have in `~/.config` keep working.

**Files Modified.** `etc/skel/.config/leftwm/keybindings.txt`, `etc/skel/.config/leftwm/sxhkd/sxhkdrc`

## 2026.10.19

### What Changed
- Added the new ohmychadwm keybindings (added to ohmychadwm today) so they work the same here:
  - Super+Ctrl+L locks the screen
  - Super+Ctrl+A opens pavucontrol
  - Super+Ctrl+Shift+A opens an AI agent (`alacritty -e claude`); Claude Code is not part of Kiro, so without it the terminal closes straight away
  - Super+Shift+F opens thunar
  - Super+Shift+B opens vivaldi
  - Super+Shift+N opens code
  - Super+Shift+M opens spotify
  - XF86AudioMicMute mutes the microphone
  - Alt+volume keys change the volume by 1%
- Left out because the key already does something else here: Super+K (focus window up in `config.ron`).

### Technical Details
- Propagated with `kiro-update-keybindings.py`, then checked by hand: the engine does not expand sxhkd `{h,j,k,l}` braces, i3 `$down`-style variables, or the WM-native configs, so it proposed some keys that were already taken.
- Super+W (close) and Super+Up/Down (focus) were not ported; they are window-manager actions, native per WM.
- `ctrl+alt+x` → `oma` was not ported: oma is ohmychadwm Appearance and only works there.
- Added the new keys to the cheatsheet and bumped its Generated date.

### Files Modified
- `etc/skel/.config/leftwm/sxhkd/sxhkdrc`
- `etc/skel/.config/leftwm/keybindings.txt`

## 2026.10.18

### What Changed
- The polybar text fallback colour is now light grey (`#e1e4e9`) instead of `#222`. Without pywal no colours reach xrdb, so both bars drew their icons and text near-black on the black bar and the top-left launcher, CB, firefox, mintstick and screenshot icons were all but invisible. Seen on a Kiro test ISO built without `python-pywal`.
- The CB button on the top bar works again, with the clicks swapped. Left click now picks a random wallpaper from the theme's `backgrounds/` folder (and regenerates the pywal colours when it is installed); right click goes back to the branded Kiro default. Before, left click only re-applied the default, so nothing visibly changed, and right click failed: it read a personal `~/Insync/Apps/Desktoppr` folder no user has.
- In VirtualBox, leftwm now uses the whole screen. The session started at 1024x768 and the VM resized the display only after login, but leftwm kept the start-up size: tiled windows, the fullscreen archlinux-logout and the wallpaper stayed in a 1024x768 corner. Worse, `monitor-layout.sh` ran `xrandr --auto`, which put a single screen back at its preferred mode (1024x768 in VirtualBox) on every theme reload.
- `monitor-layout.sh` no longer names a specific machine: the per-hostname monitor order is now a commented example with a placeholder hostname.
- leftwm now applies a saved arandr layout from `~/.screenlayout/<username>.sh` at login, like the other Kiro TWMs. Without that file it arranges the screens itself, as before.

### Technical Details
- `foreground = ${xrdb:color7:#222}` → `${xrdb:color7:#e1e4e9}` in both bar configs. `#e1e4e9` is the color7 pywal generates from the Kiro wallpaper, so the bar looks the same with or without pywal. When pywal runs, xrdb's color7 still wins.
- `scripts/wall.sh` rewritten: random pick from `~/.config/leftwm/themes/current/backgrounds/*`, set with `feh --no-fehbg --bg-fill`; its pywal branch now uses the same `color.leftwm-theme.toml` template as `wal.sh` with `wal -n`, replacing the stale `.ron` files that no longer exist. `modules.ini` `[module/changebackground]`: click-left → `wall.sh`, click-right → `wal.sh`. Tested in the KIB VM: left click logic set `kiro2.jpg`.
- `monitor-layout.sh`, one screen: when the output already has a mode it only gets `--primary`; `--auto` is kept for an output that is off. Real hardware already has its native mode at login, so nothing changes there.
- Theme `up`: in a VM (`systemd-detect-virt --vm`) a background loop compares the `xrandr` screen size with the extent of leftwm's workspaces (`leftwm-state`) for up to 30 s. On a mismatch it repaints the default wallpaper with feh, then runs `leftwm command SoftReload` once. The feh step comes first because the reload can end the loop. A marker `$XDG_RUNTIME_DIR/leftwm-vm-resize-<leftwm pid>` allows one reload per leftwm process, since the reload may run `up` again.
- `wall.sh` no longer loads pywal's `theme.toml`: `up` notes it turns the borders red.
- `monitor-layout.sh` runs `~/.screenlayout/$(whoami).sh` and exits when the file exists. It still runs from `up` before the polybar loop, so bar geometry is unaffected. Tested in the KIB VM with and without the file.

### Files Modified
- `etc/skel/.config/leftwm/themes/kiro/polybar/polybartop.config`
- `etc/skel/.config/leftwm/themes/kiro/polybar/polybarbottom.config`
- `etc/skel/.config/leftwm/themes/kiro/scripts/wall.sh`
- `etc/skel/.config/leftwm/themes/kiro/polybar/modules.ini`
- `etc/skel/.config/leftwm/themes/kiro/up`
- `etc/skel/.config/leftwm/scripts/monitor-layout.sh`

## 2026.09.27

### What Changed
- Reworded the `keybindings.txt` header: dropped "DO NOT EDIT BY HAND" and the generator name, added a line telling users it lists the default bindings and they can edit it to match their own. A user changed a binding, expected the file to update itself, and went looking for a generator that isn't part of Kiro.

### Technical Details
- `Generated:` now carries only the date, so the kiro-keybindings HTML/PDF footer (which prints everything after `Generated:`) shows a clean date. The new line is a `#` comment, which both kiro-keybindings parsers skip. Bindings unchanged.

### Files Modified
- `etc/skel/.config/leftwm/keybindings.txt`

## 2026.06.30

### What Changed
- Removed the `update-system` keybinding (`ctrl + alt + shift + F1` and `super + ctrl + shift + F1`). `update-system` is a personal maintenance script that had slipped into ohmychadwm and propagated across every Kiro environment; it is not part of the shipped desktop, so the binding is gone. The cheatsheet `keybindings.txt` was updated to match.
- Deleted the generated `keybindings.html` / `keybindings.pdf` cheatsheets — these will be regenerated by a different process.
- Collapsed the three-file leftwm config (`config.ron` + `config-qwerty.ron` + `config-azerty.ron`) down to a **single hand-maintained `config.ron`** (QWERTY). The two variants were a maintenance hazard — `config-qwerty.ron` was a byte-for-byte duplicate of `config.ron`, and any binding change had to be made in three places. AZERTY support is preserved: the 9 tag keys are now remapped *in place* by a new `scripts/set-keyboard-layout.sh`, auto-detected on theme load and reversible (QWERTY ↔ AZERTY).

### Technical Details
- Removed the two `#update-system` blocks from `sxhkd/sxhkdrc`.
- New `scripts/set-keyboard-layout.sh`: derives the AZERTY tag bindings from `config.ron` via `sed` anchored to `key: "N")` (the closing paren disambiguates from `value: "N",`), using the map `1→ampersand 2→eacute 3→quotedbl 4→apostrophe 5→parenleft 6→section 7→egrave 8→exclam 9→ccedilla`. Idempotent in both directions; with no argument it auto-detects via `setxkbmap` (`be` → AZERTY, else QWERTY restore). The transform was proven byte-identical against the now-deleted `config-azerty.ron` before removal.
- `themes/candy/up` and `themes/kiro/up`: replaced the inline `cp config-azerty.ron config.ron` blocks (duplicated swap logic) with a single call to `scripts/set-keyboard-layout.sh`.
- Workshop `.bin/give-me-azerty-be-leftwm` (separate repo): repointed from the `cp` of the deleted file to `set-keyboard-layout.sh be`.
- Skills `kiro-create-keybindings` / `kiro-keybindings-all-twms-xfce`: updated leftwm's source description (single `config.ron`, AZERTY derived in place) — the single layout-neutral `keybindings.txt` rule was already correct, so the cheatsheet itself is unchanged.

### Files Modified
- `etc/skel/.config/leftwm/sxhkd/sxhkdrc`
- `etc/skel/.config/leftwm/keybindings.txt`
- `etc/skel/.config/leftwm/themes/candy/up`
- `etc/skel/.config/leftwm/themes/kiro/up`
- `README.md`

### Files Added
- `etc/skel/.config/leftwm/scripts/set-keyboard-layout.sh`

### Files Removed
- `etc/skel/.config/leftwm/keybindings.html`
- `etc/skel/.config/leftwm/keybindings.pdf`
- `etc/skel/.config/leftwm/config-qwerty.ron`
- `etc/skel/.config/leftwm/config-azerty.ron`

## 2026.06.09

### What Changed
- The kiro leftwm theme now starts every login on the branded Kiro default wallpaper (`/usr/share/backgrounds/kiro/kiro-wallpaper.jpg`) instead of rotating through a random image from the theme's `backgrounds/` set. The `feh` line in the theme `up` script is now the single, unconditional source of the wallpaper (independent of the pywal color toggle). Random rotation is still available on demand via the right-click polybar wallpaper action (`wall.sh`).

### Technical Details
- `themes/kiro/up`: moved the `feh --bg-fill /usr/share/backgrounds/kiro/kiro-wallpaper.jpg` call out of the `else` (static) branch so it runs unconditionally after the colors block — the wallpaper is now always the branded default regardless of `use_pywal`.
- `themes/kiro/scripts/wal.sh`: removed the first-run-marker + `RANDOM`-pick rotation; pywal now derives its colorscheme from the default wallpaper and is invoked with `-n` so it no longer sets a background of its own (the `up` feh call owns the wallpaper, so the two never fight). The no-pywal `feh` fallback branch was likewise changed from `--randomize` over `backgrounds/*` to the same fixed default.

### Files Modified
- `etc/skel/.config/leftwm/themes/kiro/up`
- `etc/skel/.config/leftwm/themes/kiro/scripts/wal.sh`

## 2026.06.08

### What Changed
- Rebound `Super + F9` from `lollypop` to `virt-manager`, matching the distro-wide change applied across all Kiro environments. (The stale `#Evolution` comment above the binding was also corrected.)

### Technical Details
- Edited the `Super + F9` entry in `leftwm/sxhkd/sxhkdrc` (comment + command) and regenerated the cheatsheet (`keybindings.txt` → `keybindings.html` + `keybindings.pdf` via `kiro-keybindings-html.py`).

### Files Modified
- `etc/skel/.config/leftwm/sxhkd/sxhkdrc`
- `etc/skel/.config/leftwm/keybindings.txt`
- `etc/skel/.config/leftwm/keybindings.html`
- `etc/skel/.config/leftwm/keybindings.pdf`

## 2026.06.02

**What Changed (theme `up` autostart cleanup per the TWM autostart standard)**
- Fixed a real bug in both theme `up` files (`themes/kiro/up`, `themes/candy/up`): the line `run xfce4-clipman` called a `run()` function that was never defined, so xfce4-clipman silently never started.
- Added the canonical `run()` helper to both `up` files and converted the whole "diversity of apps" block to use it. Because a theme `up` re-runs on every theme reload — and `down` only kills polybar/fastcompmgr/dunst/volumeicon — bare `app &` launches would duplicate the other tray applets (nm-applet, pamac-tray, power-manager, blueberry, polkit, notifyd, clipman) on reload. The `pgrep`-guarded `run()` prevents that and relaunches the ones `down` does kill.
- Removed the trailing pile of commented `#caffeine/#firefox/#spotify/...` example launches.
- Removed the now-redundant manual switch scripts `.bin/give-me-azerty-be-leftwm` and `scripts/toazerty.sh` — the theme `up` already auto-detects a `be` layout and copies `config-azerty.ron` to `config.ron`.
- **Fixed the keyboard auto-detect across both themes:** quoted the test in `themes/kiro/up` (`[ $keybLayout = "be" ]` → `[ "$keybLayout" = "be" ]`, would error on an empty layout), and added the same `be`-detect to `themes/candy/up`, which previously had none — so the candy theme now also auto-loads AZERTY for `be` users. `config.ron` ships QWERTY (world default), so non-`be` users are unaffected.

**Technical Details**
- `run()` = canonical exact-match form `pgrep -x "$(basename "$1" | head -c 15)"`, matching the rest of the TWM family ([Kiro-HQ/AUTOSTART_TEMPLATE.md](/home/erik/Insync/Kiro/Kiro-HQ/AUTOSTART_TEMPLATE.md)).
- Left all load-bearing leftwm-specific logic untouched: the pywal toggle, the `monitor-layout.sh` call (leftwm's own monitor handling — NOT the `~/.screenlayout` block, since the polybar geometry loop depends on it), the `theme.ron` border fix, the `killall sxhkd` + relaunch, and the polybar multi-monitor loop. These are recorded as leftwm's documented exceptions in the standard.
- Validated both `up` scripts with `bash -n`.

**Files Modified**
- etc/skel/.config/leftwm/themes/kiro/up
- etc/skel/.config/leftwm/themes/candy/up
- etc/skel/.bin/give-me-azerty-be-leftwm (removed)
- etc/skel/.config/leftwm/scripts/toazerty.sh (removed)

## 2026.06.01

**What Changed (global keybinding to open the searchable keybindings cheatsheet)**
Added a global `super + ctrl + s` keybinding that launches `kiro-keybindings`, the new searchable Qt6/PySide6 keybindings cheatsheet shared across Kiro desktops and tiling window managers. `super + ctrl + s` is the universal cheatsheet hotkey on every Kiro TWM ("S" = Shortcuts; AZERTY-safe). The binding goes through sxhkd, which the leftwm kiro theme already starts.

**Technical Details**
- `sxhkd/sxhkdrc`: added `super + ctrl + s → kiro-keybindings` under the "SUPER + ... KEYS" section.
- `keybindings.txt`: fully regenerated by `/kiro-keybindings-all-twms`; the opener now appears under Applications & Launchers.

**Files Modified**
- etc/skel/.config/leftwm/sxhkd/sxhkdrc
- etc/skel/.config/leftwm/keybindings.txt

---

## 2026.05.27

**What Changed (re-enable mouse drag + window snap in leftwm configs)**
Synced the live working config decision into the skel tree: `disable_tile_drag` and `disable_window_snap` flipped back to `false` in all three configs, so windows can be dragged/snapped with the mouse again. An earlier sync had set these to `true`; the drag still didn't work across a reboot, so Erik reverted to the `false` (drag-enabled) values and they are now the shipped defaults.

**Technical Details**
- `config-azerty.ron`, `config-qwerty.ron`, `config.ron`: `disable_tile_drag: true → false`, `disable_window_snap: true → false` (qwerty was already `false` in HEAD; azerty + the qwerty-mirrored `config.ron` were the committed changes).
- Distro-correct files left untouched per the standing rule: `config.ron` stays a QWERTY mirror of `config-qwerty.ron` (verified identical), `themes/current` stays a relative `→ kiro` symlink.
- `themes/kiro/theme.toml` deliberately NOT synced — its diff is pure pywal runtime color pollution (col1–col15, bg/fg, border), not a config decision.

**Files Modified**
- etc/skel/.config/leftwm/config-azerty.ron
- etc/skel/.config/leftwm/config.ron

---

**What Changed (wallpaper set refresh + full skel sync from working config)**
Replaced the kiro theme's wallhaven wallpapers with a curated, downscaled `kiro1–5.jpg` set, and brought the whole `etc/skel/.config/leftwm/` tree into line with the live working config. Two machine-specific files were deliberately kept at their distro-correct values rather than mirrored.

**Technical Details**
- **Wallpapers:** `themes/kiro/backgrounds/` now ships `kiro1.jpg`–`kiro5.jpg` (72 KB–523 KB); removed `wallhaven-1ko2rv.png`, `-6k23rw.jpg`, `-9568vx.jpg`, `-9mr8r1.jpg`, `-rdjojm.jpg`.
- **Kept distro-correct (not mirrored from the working box):** `themes/current` stays a **relative** `→ kiro` symlink (the live one is an absolute `/home/erik/...` path that would break on any other machine); `config.ron` stays **QWERTY** (refreshed from `config-qwerty.ron`) — azerty is applied at runtime by `up` only for `be` keyboards.
- **Synced content changes:** `config-{azerty,qwerty}.ron` `disable_tile_drag: false → true`; `themes.toml` added (leftwm-theme community registry); plus the candy `down` script and assorted theme files brought up to date.
- **First-login default repointed:** `themes/kiro/up:36` and `themes/kiro/scripts/wal.sh:20` now reference `kiro1.jpg` (was the removed `wallhaven-1ko2rv.png`), so a fresh install opens on a fixed Kiro wallpaper again; later logins still rotate randomly with pywal colors.

**Files Modified**
- etc/skel/.config/leftwm/themes/kiro/backgrounds/ (kiro1–5.jpg added; 5 wallhaven-* removed)
- etc/skel/.config/leftwm/config.ron, config-azerty.ron, config-qwerty.ron
- etc/skel/.config/leftwm/themes.toml (new)
- etc/skel/.config/leftwm/themes/candy/down
- etc/skel/.config/leftwm/themes/kiro/up, themes/kiro/scripts/wal.sh (default wallpaper → kiro1.jpg)

---

**What Changed (multi-monitor polybar placement + monitor-layout script)**
Made polybar reliably land each bar on the correct screen on multi-monitor setups, and added a `monitor-layout.sh` that arranges connected outputs left-to-right at login. The old logic paired bars to monitors by raw `polybar -m` order, which lands bars on the wrong screen when leftwm's workspace order and polybar's monitor order disagree (e.g. after a primary-monitor swap). On a single screen the new logic degrades to the trivial `x=0 → only monitor` case, so single-monitor boxes are unaffected.

**Technical Details**
- `scripts/monitor-layout.sh` (new): detects connected outputs via `xrandr`, lays them out left-to-right (`--auto --primary --pos 0x0` for the first, `--right-of` for the rest). 0/1 screen short-circuits to enabling the single output as primary and exiting — no multi-monitor xrandr arithmetic runs. Per-hostname `PREFERRED_ORDER` override (empty default = auto-arrange in xrandr order) for boxes where X auto-detects outputs swapped. Called from each theme's `up` before the polybar loop.
- `themes/{kiro,candy}/up`: replaced `monitors=($(polybar -m | sed s/:.*//))` indexed by array position with an associative `monitor_at_x` keyed by each monitor's x-offset (parsed from `polybar -m` geometry); the bar loop then looks up `monitor_at_x[$x]` using each workspace's x from `leftwm-state`, so `mainbarN` always lands on the monitor whose workspace it controls.
- `themes/candy/up`: autostart aligned with kiro — `fastcompmgr` moved into the apps block (was a separate `command -v` guard at the bottom), `pamac-tray` and `run xfce4-clipman` added.

**Files Modified**
- etc/skel/.config/leftwm/scripts/monitor-layout.sh (new)
- etc/skel/.config/leftwm/themes/kiro/up
- etc/skel/.config/leftwm/themes/candy/up

---

**What Changed**
Rewrote README.md to match the repo's actual contents. The previous README described `etc/skel/` as "currently empty," but it is in fact a complete LeftWM setup (candy theme, polybar, sxhkd, rofi launcher, azerty/qwerty configs, ArcoLinux theme helpers). The new README documents what ships, a keybinding quick-reference, install steps (nemesis_repo + manual), and runtime dependencies. Also swapped the discontinued `atom` editor for `code` (VS Code) on `super + F2` and `super + e`, matching the other Kiro TWMs (bspwm, chadwm, ohmychadwm, qtile) — leftwm was the only one still referencing atom.

**Technical Details**
- Replaced the "currently empty — contributions welcome" note with a "What this repo ships" breakdown of `etc/skel/.config/leftwm/`.
- Added a key-bindings table sourced from `config.ron` and `sxhkd/sxhkdrc`.
- Folded the LeftWM install into a single `pacman -S edu-leftwm-git leftwm` step and added a runtime-dependency list.
- Information website link updated from erikdubois.be to kiroproject.be.
- Left the funding-footer block untouched (managed by Kiro-HQ/cascade-readme-footer.sh).
- `sxhkd/sxhkdrc`: `super + F2` and `super + e` now launch `code` instead of the discontinued `atom`; comment labels updated.

**Files Modified**
- README.md
- etc/skel/.config/leftwm/sxhkd/sxhkdrc

---

**What Changed (leftwm theme overhaul + de-brand + kiro as default)**
Made the **kiro** theme the default (`themes/current` now → `kiro`, was `candy`). De-branded the leftwm config of remaining ArcoLinux references, switched to the Kiro standard Nerd Font, and fixed the long-standing kiro window-border bug.

**Technical Details**
- **Default theme:** `themes/current` symlink `candy` → `kiro`.
- **Border bug fix:** leftwm 0.5.4 does not reliably apply borders from kiro's `theme.toml` because pywal writes invalid fields into it (`col1`–`col15`, `background`, `foreground`). Added a clean `themes/kiro/theme.ron` (candy-style: only `border_width`, `margin`, the three `*_border_color`s — canonical Kiro colors bg/default `#100418`, focused `#87cfe3`, floating `#AC23A3`) and pointed `up`'s `LoadTheme` at it.
- **Pywal toggle:** `themes/kiro/up` gained `use_pywal` (default `false`) gating `scripts/wal.sh`; when off, the theme is static (like candy). `wal.sh` also got first-login default-wallpaper logic (`~/.cache/kiro-first-wallpaper-done` marker → `wallhaven-1ko2rv.png` first, random after) and the dead `LoadTheme theme.ron` line removed; border colors pinned in `template-wal/color.leftwm-theme.toml`.
- **Font:** `SauceCodePro Nerd Font` → `JetBrainsMono Nerd Font` (installed Kiro standard) in kiro `polybar/{polybartop,polybarbottom}.config`, `polybar/scripts/rofi/powermenu.rasi`, and candy `polybar/config.ini`.
- **De-brand:** removed the dead `arcolinux-welcome-app` binding from `sxhkd/sxhkdrc`; `arcolinux-powermenu` → `edu-powermenu`; screenshot prefix `ArcoLinux-` → `Kiro-`; removed stale `arcolinux*` `# Website` lines from `scripts/toazerty.sh`.
- **Other bindings/icons:** added `ctrl + alt + End` → `alacritty -e btop`; mintstick polybar icon → USB-flash-drive glyph (U+F129B) in `polybar/modules.ini`.
- **Wallpapers:** downscaled the two 4K backgrounds (`wallhaven-9mr8r1.jpg` 11.8 MB, `wallhaven-rdjojm.jpg` 8.7 MB) to 1920×1080 so pywal mode doesn't stall.

**Files Modified**
- etc/skel/.config/leftwm/themes/current (symlink → kiro)
- etc/skel/.config/leftwm/themes/kiro/theme.ron (new), theme.toml, up, down, scripts/wal.sh, template-wal/color.leftwm-theme.toml
- etc/skel/.config/leftwm/themes/kiro/polybar/{polybartop.config, polybarbottom.config, modules.ini, scripts/rofi/powermenu.rasi}
- etc/skel/.config/leftwm/themes/kiro/backgrounds/{wallhaven-9mr8r1.jpg, wallhaven-rdjojm.jpg}
- etc/skel/.config/leftwm/themes/candy/polybar/config.ini
- etc/skel/.config/leftwm/sxhkd/sxhkdrc
- etc/skel/.config/leftwm/scripts/toazerty.sh

---

**What Changed (sxhkd auto-launch, keybind de-conflict, hardware-aware monitor layout)**
sxhkd was shipped but never started, so its bindings were dormant — both themes now launch it. Removed sxhkd bindings that collided with leftwm's own keys, and added a new monitor-layout script that arranges screens by detected hardware.

**Technical Details**
- **sxhkd auto-launch:** both `themes/kiro/up` and `themes/candy/up` now start `sxhkd -c ~/.config/leftwm/sxhkd/sxhkdrc &`, each preceded by `killall sxhkd 2>/dev/null` so switching themes doesn't stack duplicate daemons (kiro previously launched no sxhkd at all; candy launched it without the guard).
- **Keybind de-conflict (`sxhkd/sxhkdrc`):** removed `super + w` (vivaldi — collided with leftwm `SwapTags`) and `super + h` (htop — collided with leftwm `FocusWorkspacePrevious`); removed `super + shift + Return` (thunar) and `super + shift + d` (dmenu) as exact duplicates of leftwm's own bindings; removed `ctrl + alt + n` (btop — duplicate of `ctrl + alt + End`). leftwm's `config.ron` is now the sole owner of those combos.
- **Monitor layout (`scripts/monitor-layout.sh`, new):** detects connected outputs via xrandr and arranges them left-to-right. Single screen → enable as primary; 2+ → place known outputs in `PREFERRED_ORDER` then append the rest. `PREFERRED_ORDER` is empty by default (generic auto-arrange) with a per-hostname override; ships with the `hq` branch as a worked example, documented for users to adapt (incl. an `arandr` GUI tip). Both up scripts call it before the polybar loop so bars get the corrected geometry.

**Files Modified**
- etc/skel/.config/leftwm/sxhkd/sxhkdrc
- etc/skel/.config/leftwm/themes/kiro/up
- etc/skel/.config/leftwm/themes/candy/up
- etc/skel/.config/leftwm/scripts/monitor-layout.sh (new)

## 2026.05.26

**What Changed**
Replaced picom (and the compton fallback) with fastcompmgr as the compositor. The boot launch, shutdown, and toggle now use fastcompmgr, and the compositor-toggle keybind moved to the unified `super + g` (was `ctrl + alt + o`).

**Technical Details**
- `themes/candy/up`: the `picom`/`compton` detection-and-launch block → a single `fastcompmgr -c &` guarded on `command -v fastcompmgr`.
- `themes/candy/down`: `pkill compton` / `pkill picom` → `pkill fastcompmgr`.
- `sxhkd/sxhkdrc`: toggle binding `ctrl + alt + o` → `super + g`.
- Both toggle scripts (`scripts/picom-toggle.sh` and `themes/candy/scripts/picom-toggle.sh`) renamed to `fastcompmgr-toggle.sh` (simple on/off toggle — fastcompmgr takes no config file).
- Deleted the now-unused `themes/candy/picom.conf`.

**Files Modified**
- etc/skel/.config/leftwm/themes/candy/up
- etc/skel/.config/leftwm/themes/candy/down
- etc/skel/.config/leftwm/sxhkd/sxhkdrc
- etc/skel/.config/leftwm/scripts/fastcompmgr-toggle.sh (created, replaces picom-toggle.sh)
- etc/skel/.config/leftwm/themes/candy/scripts/fastcompmgr-toggle.sh (created, replaces picom-toggle.sh)
- etc/skel/.config/leftwm/scripts/picom-toggle.sh (deleted)
- etc/skel/.config/leftwm/themes/candy/scripts/picom-toggle.sh (deleted)
- etc/skel/.config/leftwm/themes/candy/picom.conf (deleted)

## 2026.05.18

**What Changed**
Session-start housekeeping: added required project stubs (CHANGELOG.md, CLAUDE.md, IDEAS.md, TODO.md).

**Technical Details**
No code changes; stub files created per global CLAUDE.md workflow requirements.

**Files Modified**
- CHANGELOG.md (created)
- CLAUDE.md (created)
- IDEAS.md (created)
- TODO.md (created)
