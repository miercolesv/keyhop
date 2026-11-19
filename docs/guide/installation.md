# Installation

The [Getting started](/guide/getting-started) page covers the short version.
This page has the details.

## Requirements

* macOS 11 or newer, a Linux desktop (X11 or Wayland), or Windows 10/11.
* To build from source: a Rust toolchain (install it with rustup). No other
  build tools are needed.

## Pre-built binaries

Each [release](https://github.com/miercolesv/keyhop/releases) has a binary per
platform plus a `SHA256SUMS` file. Check the download, then run `setup` from it:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing   # Linux: sha256sum -c …
chmod +x keyhop && ./keyhop setup
```

## Guided setup (recommended)

```sh
cargo build --release
./target/release/keyhop setup
```

`keyhop setup`:

1. Copies the binary to a fixed place, `~/.local/bin/keyhop`
   (`%LOCALAPPDATA%\keyhop\keyhop.exe` on Windows), so the service and the
   permissions don't depend on the build folder.
2. Asks a few yes/no questions and writes `~/.config/keyhop/keyhop.conf`
   (`%APPDATA%\keyhop\keyhop.conf` on Windows). Keyboard features are offered
   only when a supported keyboard is connected, and terminal hints only when
   your shell is zsh. An existing config is updated, never replaced; on a second
   run, Enter keeps your current answer.
3. For terminal hints, installs the zsh hook into the config folder and adds one
   `source` line to the end of `~/.zshrc`. The first change makes a backup at
   `~/.zshrc.keyhop-backup`; the line is never added twice.
4. Optionally installs the login service (see below).
5. On Linux, prints the commands that give your user access to input devices.

It is safe to run again whenever you want to change something.

## Permissions

**macOS.** keyhop needs **Accessibility** and **Input Monitoring**. When the
service starts without them, macOS shows its own prompts for the keyhop
binary: switch it on in both lists (System Settings → Privacy & Security). The
service restarts by itself and works within about 10 seconds. When you run
`keyhop run` from a terminal instead, macOS asks for the terminal app.

macOS ties the permission to the exact binary. After installing a new build,
you may have to switch keyhop off and on again in both lists.

If a password field has focus, macOS Secure Input hides keystrokes from every
app like keyhop. That is expected.

**Linux.** Once, then log out and back in:

```sh
sudo usermod -aG input "$USER"
sudo cp packaging/99-keyhop-uinput.rules /etc/udev/rules.d/
sudo modprobe uinput && echo uinput | sudo tee /etc/modules-load.d/uinput.conf
sudo udevadm control --reload && sudo udevadm trigger
```

The rule also gives access to the raw HID interface of supported keyboards,
which `keyhop device` and the keyboard lighting use.

**Windows.** Nothing to set up. keyhop can't control apps running as
administrator unless keyhop itself runs as administrator.

## Login service

`keyhop install-service` (also offered by `keyhop setup`) starts `keyhop run`
at login:

| OS | How | Log |
|---|---|---|
| macOS | launchd agent `~/Library/LaunchAgents/dev.keyhop.plist` | `~/Library/Logs/keyhop.log` |
| Linux | systemd user unit `~/.config/systemd/user/keyhop.service` | `journalctl --user -u keyhop -f` |
| Windows | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | — |

## Updating

Download the new release and run `./keyhop setup` from it, or rebuild:

```sh
git pull
cargo build --release
./target/release/keyhop setup     # copies the new binary and restarts the service
```

On macOS, re-enable keyhop under Accessibility and Input Monitoring if the
prompts appear again.

## Uninstalling

The steps below remove the installed binary, login service, configuration,
pairing identity and trust store, terminal hook, and platform-specific setup.
Deleting the configuration is permanent; skip the command that removes the
`keyhop` config directory if you want to keep your settings and pairing data.

Settings written to the keyboard (polling rate, keys, and lighting) stay in the
keyboard. Change them back with `keyhop device` or the vendor's app **before**
deleting the binary.

### macOS

```sh
launchctl unload -w "$HOME/Library/LaunchAgents/dev.keyhop.plist" 2>/dev/null || true
pkill -x keyhop 2>/dev/null || true
rm -f "$HOME/Library/LaunchAgents/dev.keyhop.plist" \
      "$HOME/Library/Logs/keyhop.log" \
      "$HOME/.local/bin/keyhop"
rm -rf "${XDG_CONFIG_HOME:-$HOME/.config}/keyhop"
```

In **System Settings → Privacy & Security**, open **Accessibility** and
**Input Monitoring**, select **keyhop**, and click **−** to remove its entry.
Do not remove entries for your terminal app; macOS may share those permissions
with other commands that you run in the terminal.

If you enabled terminal hints, follow the [zsh cleanup](#zsh-cleanup) below.

### Linux

```sh
systemctl --user disable --now keyhop.service
pkill -x keyhop 2>/dev/null || true
rm -f "$HOME/.config/systemd/user/keyhop.service" \
      "$HOME/.local/bin/keyhop"
systemctl --user daemon-reload
systemctl --user reset-failed keyhop.service 2>/dev/null || true
rm -rf "${XDG_CONFIG_HOME:-$HOME/.config}/keyhop"
sudo rm -f /etc/udev/rules.d/99-keyhop-uinput.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

If you followed the Linux permission setup only for keyhop, also remove the
module-load file and your `input` group membership:

```sh
sudo rm -f /etc/modules-load.d/uinput.conf
sudo gpasswd -d "$USER" input
```

Only do this if no other software needs `uinput` or your membership in the
`input` group. The group change takes effect after you log out and back in. The
already-loaded module is released after a reboot; if nothing else is using it,
you can unload it immediately with `sudo modprobe -r uinput`.

If you enabled terminal hints, follow the zsh cleanup below.

### Windows

Run these commands in Command Prompt (`cmd.exe`):

```bat
taskkill /F /IM keyhop.exe
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v keyhop /f
rmdir /s /q "%LOCALAPPDATA%\keyhop"
rmdir /s /q "%APPDATA%\keyhop"
```

`taskkill` reports an error if keyhop is not running; you can continue in that
case. Windows does not retain any other keyhop permissions or drivers.

### zsh cleanup

On macOS or Linux, edit `~/.zshrc` and remove the keyhop comment and hook line,
which look like this (the path can differ if `XDG_CONFIG_HOME` is set):

```sh
# keyhop: light the keys that can come next while typing
source "$HOME/.config/keyhop/keyhop-hints.zsh"
```

The actual hook line added by setup uses an expanded absolute path rather than
`$HOME`. Do not restore `~/.zshrc.keyhop-backup` over your current file unless
you are sure that you want to discard every zsh change made since installation.
After checking that you no longer need that backup, remove it too:

```sh
rm -f "$HOME/.zshrc.keyhop-backup"
```

### Files not removed automatically

Uninstalling does not delete files received through keyhop. By default they are
in `~/Downloads/keyhop`; check `receive_dir` in your config if you changed it.
Delete those files only if you no longer want them. Also delete the downloaded
release archive, extracted binary, or source checkout yourself if you no longer
need them.

The other computer in a pair keeps its trust entry for this computer. You can
remove it there with `keyhop untrust <name>`; deleting this computer's
`identity.key` means the old pairing can no longer be used.
