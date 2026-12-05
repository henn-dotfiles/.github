# Hendra's Dotfiles

An Ubuntu 26.04 desktop on [labwc](https://github.com/labwc/labwc) with
[DMS](https://github.com/duxlabs-dev/dux-shell) as the shell. The core
follows upstream master ("rolling"): wlroots, labwc, DMS and its greeter are
built from source with a set of patches on top. Built for a Lenovo LOQ
laptop (Intel iGPU + NVIDIA dGPU), but the desktop itself is not tied to it.

## Repositories

| Repo | What it is |
|---|---|
| [desktop](https://github.com/henn-dotfiles/desktop) | `install.sh`: builds and installs the whole stack below at pinned commits. Start here. |
| [dotfiles](https://github.com/henn-dotfiles/dotfiles) | User config (labwc, DMS, scripts) for GNU Stow, plus a few system files under `etc/` and `usr/`. |
| [wlroots](https://github.com/henn-dotfiles/wlroots) | wlroots master (0.21-dev) + patches |
| [labwc](https://github.com/henn-dotfiles/labwc) | labwc master + patches (per-output workspaces, snap layouts, wlroots 0.21 port, ...) |
| [dux-shell](https://github.com/henn-dotfiles/dux-shell) | DMS master + patches (display mode, file chooser portal, lock and session fades, ...) |
| [dux-greeter](https://github.com/henn-dotfiles/dux-greeter) | dms-greeter master + fade patch |
| [TLP](https://github.com/henn-dotfiles/TLP) | TLP master packaged as debs, for `tlp-pd` (power profiles in DMS) |
| [plymouth](https://github.com/henn-dotfiles/plymouth) | Ubuntu plymouth + keep the splash on screen until the greeter draws |
| [boot-splash](https://github.com/henn-dotfiles/boot-splash) | Seamless OEM-logo boot. LOQ-specific: pinned to one kernel, changes the boot chain. |

Each fork keeps one patch per `henn/<name>` branch, merged into its default
branch `henn/main`. `PATCHED.md` in each fork lists the patches.

## Install

On Ubuntu 26.04:

```sh
# 1. The desktop stack (into /opt/henn, plus TLP debs). Takes a while.
git clone https://github.com/henn-dotfiles/desktop.git
cd desktop && ./install.sh

# 2. The config.
sudo apt install stow
git clone https://github.com/henn-dotfiles/dotfiles.git ~/dotfiles
cd ~ && stow dotfiles
```

Then log in to the labwc session. The dotfiles were written for one machine:
read [Install with an AI agent](#install-with-an-ai-agent) for what to adapt,
or hand that prompt to your agent.

## Install with an AI agent

Paste this into a coding agent with shell access (Claude Code, OpenCode,
Codex, ...) on the machine you want to set up:

````text
Install the henn-dotfiles desktop (labwc + DMS on a patched, rolling wlroots
stack) on this machine. Sources: https://github.com/henn-dotfiles/desktop and
https://github.com/henn-dotfiles/dotfiles. Read both READMEs and the desktop
repo's install.sh before running anything.

Rules:
- Ask me before every command that needs sudo, and before changing anything
  outside my home directory. Show what it will change.
- Never overwrite an existing file of mine. Move it to <file>.bak first and
  tell me.
- Do not install boot-splash or the plymouth fork. They change the boot chain
  and are pinned to one laptop and kernel.
- Stop and report if a step fails. Do not work around it by skipping parts.

Steps:
1. Check the machine: Ubuntu 26.04 (lsb_release -a), CPU, RAM, GPUs
   (lspci -k | grep -A3 VGA), laptop model
   (cat /sys/class/dmi/id/product_name), and whether labwc, DMS, TLP or
   power-profiles-daemon are already installed. Summarize it to me.
2. Desktop stack: clone henn-dotfiles/desktop and run ./install.sh.
   Builds use 8 jobs by default; with less than 16 GB of RAM set
   HENN_JOBS=4. It adds the DMS PPAs, builds into /opt/henn, diverts
   /usr/bin/dms and /usr/bin/quickshell, and replaces Ubuntu's TLP with debs
   that include tlp-pd. If I use power-profiles-daemon or another power
   manager, ask me before the tlp component (or run install.sh with the
   other components only: deps wlroots labwc quickshell dms greeter).
3. Dotfiles: clone henn-dotfiles/dotfiles to ~/dotfiles (default branch
   labwc-dms). Before stowing:
   - Replace the hard-coded home /home/nata with my $HOME in every tracked
     file (grep -rl /home/nata). Commit that in the clone.
   - Run `cd ~ && stow -n -v dotfiles` first. Back up whatever it reports as
     a conflict, then `stow dotfiles`.
   - Build the helper the screen-share chooser needs from
     src/wlr-toplevel-outputs (wayland-scanner client-header and
     private-code from the XML in that folder, then
     gcc main.c <generated>.c -lwayland-client -o ~/.local/bin/wlr-toplevel-outputs).
   - The Super+Shift+P keybind runs phone-display, which is not in this org.
     Remove it from ~/.config/labwc/rc.xml.
4. Adapt to this machine, telling me each change:
   - ~/.config/labwc/autostart sets the scale on output eDP-2. Use my
     internal panel's name (wlr-randr inside the session) or drop the line.
   - .local/bin/labwc-patched (the session launcher) has NVIDIA/HDMI
     handling for a hybrid laptop. Keep it on Intel+NVIDIA; on other
     hardware check it does nothing harmful and say what it does.
5. System files in ~/dotfiles/etc and ~/dotfiles/usr (listed in copy.txt) are
   copies, not stowed. Install only the ones that apply, each with my OK:
   - usr/share/wayland-sessions/labwc-patched.desktop (the session entry,
     fix its Exec path): yes.
   - etc/greetd/config.toml (greetd + dms-greeter login screen): only if I
     want that login manager. Check greetd is installed and its user exists.
   - etc/apt/preferences.d/henn-tlp: only if the tlp component was installed.
   - etc/tlp.conf, etc/keyd, nvidia-audio-kick, 99-loq-micmute-wmi.rules,
     the logind lid setting: hardware- or taste-specific. Show me each one
     and let me decide.
6. Tell me how to log in (the "labwc 0.20 (patched wlroots)" session) and
   list everything you changed, backed up or skipped.
````

## Updating

`desktop/versions.env` pins every component. Pull the desktop repo and run
`./install.sh` again: only components whose pin changed are rebuilt.
