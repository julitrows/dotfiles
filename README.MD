# Dotfiles

After an org-wide issue with some security software rollout on a company I work for that resulted in my laptop being wiped without a chance for backups, I had to restart my config from scratch. I usually would back my files up before going to a new laptop so I had something to work on, but disaster struck me hard.

I decided then it was finally a good time to set up a dotfiles repo and learn more about these config files and how to maintain them properly.

[Docs & Intro](https://www.daytona.io/dotfiles/ultimate-guide-to-dotfiles)

## Branches

- `main` branch is my personal laptop: old trusty intel macbook from 2021. What's there works but it is basic. Things may be missing.
- `work-machine` is the work laptop I use now: an M3. This branch will see most movement. Some things will eventually end up in the `main` branch.
- `omarchy-mac` (this branch) is a T2 MacBook running [Omarchy](https://omarchy.org/) (Arch Linux). It only has config for software installed there.

## Dependencies

- `git-delta`: used by the git and lazygit configs.
- `lazygit` 0.66 or newer: older versions may not know the `diffRenderers` setting.
- `gh` and `glab`: git credential helpers.
- `pry` (and `pry-byebug` for the debug shortcuts): used by `.pryrc`.

## How to use the files

1. Clone the repo to `~/code/dotfiles` and check out this branch.
2. Except for `.gitignore` and this `README`, the repo structure mirrors your `~` folder.
3. Symlink individual files, not folders, since many config folders also hold app state. Back up any existing file first.

```sh
mkdir -p ~/.config/git ~/.config/lazygit
ln -s ~/code/dotfiles/.config/git/config ~/.config/git/config
ln -s ~/code/dotfiles/.config/lazygit/config.yml ~/.config/lazygit/config.yml
ln -s ~/code/dotfiles/.pryrc ~/.pryrc
```

4. Programs can write through the links (for example `git config --global` or lazygit migrations), so check `git diff` before pushing: this repo is public.
