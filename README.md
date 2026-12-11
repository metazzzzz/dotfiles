# dotfiles (linux-server)

Minimal setup for an Ubuntu/Debian server: zsh and Neovim only.
The full macOS setup lives on the `main` branch.

## Setup

```sh
sudo apt install -y zsh git
git clone -b linux-server https://github.com/Sokmeta-Reth/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
./install
./sync
```

Then log out and back in to start zsh. No fonts are needed on the server: set
`MesloLGS NF` in the terminal you connect from.

## Shell

zsh with [zinit](https://github.com/zdharma-continuum/zinit) as the plugin manager (installed by `zsh/install`). Plugins are listed in `zsh/plugins`:

- zsh-syntax-highlighting, zsh-completions, zsh-autosuggestions
- fzf-tab for fuzzy completion
- Oh My Zsh snippets: git, docker-compose, command-not-found

Prompt is [Powerlevel10k](https://github.com/romkatv/powerlevel10k), config in `zsh/p10k-dark`.

## Commands

| Command     | What it does                                                                  |
| ----------- | ----------------------------------------------------------------------------- |
| `./install` | Installs apt packages, runs each `<topic>/install` (zinit, fzf, Neovim), sets zsh as login shell |
| `./sync`    | Symlinks every file listed in `<topic>/links`. Existing files are moved to `~/.dotfiles-backup/` |

Both are safe to re-run. Re-running `./install` also upgrades Neovim and fzf.

## Structure

Each folder is a topic. A topic can have any of these files:

| File       | Used by    | Purpose                                         |
| ---------- | ---------- | ----------------------------------------------- |
| `install`  | `./install` | One-time setup (clone a plugin, download a binary) |
| `links`    | `./sync`    | `<file> <destination>` per line                 |
| `path`     | zshrc      | PATH and environment variables                  |
| `alias`    | zshrc      | Aliases                                         |
| `function` | zshrc      | Shell functions                                 |
