# Personal Linux Config

My dotfiles and setup for [Omarchy](https://omarchy.org) (Arch + Hyprland). This repo lets me reproduce my desktop environment on a new machine without re-configuring everything by hand.

## What's in here

| Path | What it is |
|---|---|
| `.config/` | App configs — Hyprland, Waybar, Alacritty/Ghostty/Kitty, Neovim, tmux, git, starship, mako, kanshi, btop, fastfetch, walker, and Omarchy's own config overrides |
| `wallpapers/` | Wallpaper images |
| `native-pkgs.txt` | Explicitly installed official-repo packages (`pacman -Qqen`) |
| `aur-pkgs.txt` | Explicitly installed AUR packages (`pacman -Qqem`) |
| `.gitignore` | Excludes generated/cache/personal-data folders that don't belong in version control (see below) |

**Intentionally not tracked** (see `.gitignore`): `mozilla/`, `Signal/`, `.android/`, `Code/Cache`, `Code/CachedData`, `Code/logs`, `Code/User/workspaceStorage`, `Lens/`, `dconf/`. These are browser profiles, message databases, emulator images, and IDE caches — either too large for git, machine/session-specific, or fully regenerable on first launch.

## Setting up a new machine

### 1. Install Omarchy

Do a normal (or "Free space install" if dual-booting Windows) Omarchy install first. This repo assumes you're starting from a working Omarchy base, not building Arch from scratch — see the [Omarchy manual](https://omarchy.org/manual/) for the install itself.

### 2. Clone this repo

```bash
git clone git@github.com:baris-batur/personal-linux-config.git ~/personal-linux-config
cd ~/personal-linux-config
```

### 3. Install the packages

```bash
sudo pacman -S --needed - < native-pkgs.txt
yay -S --needed - < aur-pkgs.txt
```

`--needed` skips anything already installed, so this is safe to re-run if it fails partway through.

> If these lists are stale, regenerate them on the *old* machine before migrating:
> ```bash
> pacman -Qqen > native-pkgs.txt
> pacman -Qqem > aur-pkgs.txt
> ```

### 4. Link the dotfiles into place

Symlinking (rather than copying) means future edits to `~/.config/*` are already tracked by this repo:

```bash
for d in hypr waybar alacritty ghostty kitty nvim tmux git mako kanshi btop fastfetch walker omarchy; do
  rm -rf ~/.config/"$d"
  ln -s ~/personal-linux-config/.config/"$d" ~/.config/"$d"
done
```

Leave `~/.local/share/omarchy` alone — that's Omarchy's own code, managed by its updater. Only override values via `~/.config`.

### 5. Copy the wallpapers

```bash
cp -r wallpapers/ ~/Pictures/wallpapers
```
(adjust the destination to wherever your Hyprland/Omarchy background config points)

### 6. Handle what's *not* in this repo

None of the following are tracked here — set them up fresh on the new machine:

- **SSH keys** — generate new ones (`ssh-keygen`) or copy securely from the old machine, then re-add to GitHub/servers
- **GPG keys** — re-import if you use commit signing
- **Browser** — sign in to Firefox Sync / Chrome sync to pull back bookmarks and saved logins
- **Signal Desktop** — re-link as a new device (won't restore history unless contacts still have it)
- **KeePassXC** — copy your `.kdbx` database file over separately; it's deliberately not in this repo
- **Wi-Fi / Bluetooth** — reconnect networks and re-pair devices (or copy `/etc/NetworkManager/system-connections/` if you want saved Wi-Fi passwords to carry over)

### 7. Redo hardware-specific settings

- **Monitors** — `Super + Alt + Space` → Setup → Monitors. Resolution/refresh rate/position are laptop-specific; don't assume the old config just works.
- **GPU drivers** — confirm the right driver is installed for this machine's GPU (NVIDIA/AMD/Intel differ).
- **Input** — re-check touchpad/keyboard settings via Setup → Input if the new machine's hardware differs.

### 8. Verify

Reboot, confirm the theme, keybindings, and autostart apps (`~/.config/hypr/autostart.lua`) all came through correctly. Run through a normal day before wiping the old machine.

## Keeping this repo up to date

After changing a config on any machine:

```bash
cd ~/personal-linux-config
git add .
git commit -m "Describe what changed"
git push
```

Periodically refresh `native-pkgs.txt` / `aur-pkgs.txt` so newly installed apps aren't lost on the next migration.

## Gotchas

- Never `git clone` something directly into `wallpapers/` (or any tracked folder) — a nested `.git` directory gets picked up as thousands of loose files on the next `git add` and can blow past GitHub's pack size limit.
- Keep cache/profile-heavy app folders (browsers, IDEs, emulators) out of git entirely — sync those separately if needed, they don't belong in a config repo.
