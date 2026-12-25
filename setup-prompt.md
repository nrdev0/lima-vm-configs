# Dev VM setup prompt

You are setting up a new Ubuntu 26.04 (arm64) VM as a general development
environment. You are running inside the VM as a regular user with passwordless
`sudo`. Bring the VM to the state below, check it, and write a report.

## Rules

- Check what is already there first. This prompt must be safe to run again.
- Use only official sources: Ubuntu packages, or the tool's own documented
  repository or installer. Check the current official instructions before
  installing from outside Ubuntu.
- Back up any existing config file before changing it.
- Do not ask for, read, or store passwords, tokens, or keys. The user signs in
  to services after you finish.
- Do not change or delete anything already in `/mnt/agents`. It is a folder on
  the user's Mac.
- Do not restart the VM. If a restart is needed, say so in the report.
- If a step fails, fix the cause or report it. Do not skip it silently.
- Do not install anything that is not listed here. Suggest extras in the report.

## Required state

### System

- All Ubuntu packages are up to date.
- Automatic security updates are on, without automatic restarts.

### Folders

- `~/dev` exists on the VM disk. All projects go here.
- `~/agents` is a symlink to `/mnt/agents`, with `in` and `out` folders inside.
  If `/mnt/agents` is not mounted, stop and tell the user.

### Command-line tools

- From Ubuntu: `build-essential`, `curl`, `fd-find`, `fzf`, `git`, `jq`,
  `ripgrep`, `rsync`, `starship`, `unzip`, `zip`, `zsh`,
  `zsh-autosuggestions`, `zsh-syntax-highlighting`.
- `fd` works as a command. Ubuntu installs it as `fdfind`.
- GitHub CLI (`gh`) from GitHub's official apt repository, because Ubuntu's
  version is old.

### Languages

- `mise` manages language versions, so each project can choose its own.
- Node.js LTS is the global default in `mise`.
- `uv` manages Python versions and projects. Leave Ubuntu's own Python alone.
- Do not install other languages. Projects add them through `mise` when needed.

### Docker

- Docker Engine, Buildx, and Compose from Docker's official apt repository.
- Docker starts at boot.
- The user is in the `docker` group.

### Shell

- `zsh` is the login shell.
- The shell config is in this repo, in `dotfiles/`. Do not write your own, copy
  it, symlink it, or edit it. If it has a problem, report it.
- `~/.zshenv` contains this line:

  ```zsh
  [[ -r "$HOME/dev/lima-vm-configs/dotfiles/zshenv" ]] && source "$HOME/dev/lima-vm-configs/dotfiles/zshenv"
  ```

- `~/.zshrc` contains this line:

  ```zsh
  [[ -r "$HOME/dev/lima-vm-configs/dotfiles/zshrc" ]] && source "$HOME/dev/lima-vm-configs/dotfiles/zshrc"
  ```

- Keep any other lines in those two files. Lima and some installers add their
  own. Do not add `mise`, `fzf`, or `starship` setup there, because the repo's
  files already do it.
- `opencode`, `mise`, `uv`, and `node` all work in a new `zsh` login shell.
  OpenCode is already installed in `~/.opencode/bin`.
- Do not set `TERM` in any shell config.

### Git

- The default branch is `main`, and `git pull` only fast-forwards.
- Leave the user's name and email unset. The user adds them later.

## Checks

Run every check and record the real output. Use a new `zsh` login shell, so you
test what the user will get.

1. Print the version of `git`, `gh`, `mise`, `node`, `uv`, `docker`,
   `docker compose`, `docker buildx`, `opencode`, `rg`, `fd`, `fzf`,
   and `jq`.
2. Run `sudo docker run --rm hello-world`. Your session does not have the new
   group yet, so `sudo` is expected here.
3. Run `sudo docker run --rm --platform linux/amd64 alpine uname -m`. It should
   print `x86_64`. Rosetta provides this, so do not install QEMU.
4. Confirm that `docker` is enabled and that the user is in the `docker` group.
5. Create, read, and delete a test file in `~/agents/out`.
6. Run a one-line Python script with `uv run`.
7. Confirm the user's login shell with `getent passwd`.
8. Check for failed services with `systemctl --failed`.
9. Check whether `/var/run/reboot-required` exists.
10. Run `TERM=xterm-256color zsh -lic 'whence -w _zsh_autosuggest_start _zsh_highlight prompt_starship_precmd'`.
    It should list three functions and print no errors.
11. Run `git status --short` in this repo. It should print nothing.

## Report

Write `~/agents/out/setup-report.md` with:

- The result of each check, marked pass or fail.
- What you installed, with versions and sources.
- Config files you created or changed.
- Problems, workarounds, and anything the user still needs to do.

Then give the user a short summary and remind them to do the "Finish" steps in
`README.md`.
