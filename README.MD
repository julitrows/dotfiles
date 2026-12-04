# Dotfiles

After an org-wide issue with some security software rollout on a company I work for that resulted in my laptop being wiped without a chance for backups, I had to restart my config from scratch. I usually would back my files up before going to a new laptop so I had something to work on, but disaster struck me hard.

I decided then it was finally a good time to set up a dotfiles repo and learn more about these config files and how to maintain them properly.

[Docs & Intro](https://www.daytona.io/dotfiles/ultimate-guide-to-dotfiles)

## Branches

- `intel-macos` branch is my personal laptop: old trusty intel macbook from 2021. What's there works but it is basic. Things may be missing.
- `macos-work` is a generic starting point for an Apple Silicon work laptop. It has no employer-specific config.
- `omarchy-mac` (this branch) is a T2 MacBook running [Omarchy](https://omarchy.org/) (Arch Linux). It only has config for software installed there.

## Dependencies

- `mise`: creates the links (`mise.toml`).
- `git-delta`: used by the git and lazygit configs.
- `lazygit` 0.66 or newer: older versions may not know the `diffRenderers` setting.
- `gh` and `glab`: git credential helpers.
- `pry` (and `pry-byebug` for the debug shortcuts): used by `.pryrc`.

## How to use the files

The repo structure mirrors your `~` folder. `mise.toml` links every file in it to the same path under `~`, except the ones it excludes.

```sh
git clone -b omarchy-mac https://github.com/julitrows/dotfiles.git ~/code/dotfiles
cd ~/code/dotfiles
mise trust                 # once per machine
mise dot apply --dry-run   # preview
mise dot apply
```

- `mise dot apply` stops if a real file is in the way. `--force` replaces it and discards its content, so back it up or copy it into the repo first.
- To add a file, put it in the repo at the same path it has under `~` and apply again.
- After Omarchy updates, check `mise dot status` and `git status`: some tools replace links or write through them.
- This repo is public. `~/.config/omarchy/shell.json` stays out because it has coordinates and Omarchy replaces links to it.

## Packages and plugins

`lists/` holds what was added on top of a stock Omarchy install. It is not linked. To refresh it from this machine, run `mise run lists` (or `scripts/update-lists`, optionally with `pacman`, `aur` or `plugins`), then review `git diff lists/`. Packages that Omarchy installs but that aren't in its package lists (base system, hardware support, migrations) go in `lists/ignore.txt`.

```sh
sudo pacman -S --needed - < lists/pacman.txt
omarchy pkg aur add $(cat lists/aur.txt)
while read -r url <&3; do omarchy plugin add "$url" --enable; done 3< lists/plugins.txt
```

`t2bce_audio-alsa-ucm-conf` (T2 audio) is also installed but is not in the pacman repos or the AUR, so it is not listed.
