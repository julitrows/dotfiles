# Dotfiles

After an org-wide issue with some security software rollout on a company I work for that resulted in my laptop being wiped without a chance for backups, I had to restart my config from scratch. I usually would back my files up before going to a new laptop so I had something to work on, but disaster struck me hard.

I decided then it was finally a good time to set up a dotfiles repo and learn more about these config files and how to maintain them properly.

[Docs & Intro](https://www.daytona.io/dotfiles/ultimate-guide-to-dotfiles)

## Branches

- `intel-macos` branch is my personal laptop: old trusty intel macbook from 2021. What's there works but it is basic. Things may be missing.
- `macos-work` (this branch) is a generic starting point for an Apple Silicon work laptop. It has no employer-specific config.

## Dependencies

- Homebrew. Use `brew bundle install` to install deps listed on the [`Brewfile`](https://github.com/julitrows/dotfiles/blob/macos-work/Brewfile). Some like postgres and redis need some additional set up as services in the OS.
- Oh My Zsh.

## How to use the files

1. Clone the repo somewhere. Example: `/Users/<you>/Code/dotfiles`
2. Except for `.gitignore` and this `README`, assume the repo structure resembles your `~` folder (`/Users/<you>/`).
3. You'll need to create symlinks from the right place to the file in the repo. Eg:

```sh
/Users/<you>$ ln -s /Users/<you>/Code/dotfiles/.wezterm.lua .wezterm.lua

# Check its there:
/Users/<you>$ ls -lha
# ...
lrwxr-xr-x@  1 <you>  staff    26B Jun 17 14:13 .wezterm.lua -> Code/dotfiles/.wezterm.lua
# ...
```

4. If the file is supposed to be in a folder, you'll need to recreate the structure

```sh
/Users/<you>$ mkdir -p .config/lazygit
/Users/<you>$ cd .config/lazygit
/Users/<you>/.config/lazygit$ ln -s /Users/<you>/Code/dotfiles/.config/.lazygit/config.yml config.yml

# Check its there:
/Users/<you>/.config/lazygit$ ls -lha
# ...
lrwxr-xr-x@ 1 <you>  staff    53B Jun 17 15:00 config.yml -> /Users/<you>/Code/dotfiles/.config/lazygit/config.yml
# ...
```

## Work config

This repo is public. Keep employer URLs, hosts, account IDs, emails and Jira config out of it. `examples/` has placeholder AWS and SSH files to copy to `~/.aws/config` and `~/.ssh/config`; don't symlink them. For a work git email, use an `includeIf` in a file outside the repo.
