# Lima VM configs

A general development VM for an Apple Silicon Mac, run with
[Lima](https://lima-vm.io/) and set up by an AI agent.

| File | Purpose |
| --- | --- |
| `devbox.yaml` | Lima config: Ubuntu 26.04, 4 CPUs, 6 GiB memory, 100 GiB disk. |
| `setup-prompt.md` | Tells the agent what to install and check inside the VM. |
| `rex-setup-prompt.md` | Optional. Tells the agent how to add a Rex server. |
| `dotfiles/` | zsh and Starship prompt settings for the VM. |

## Create the VM

Requires Lima 2.3 or later.

**On the Mac:**

```bash
softwareupdate --install-rosetta
mkdir -p ~/agents/in ~/agents/out
git clone https://github.com/nrdev0/lima-vm-configs.git
cd lima-vm-configs
limactl start --name=devbox devbox.yaml
```

If Lima asks, choose to proceed with the current configuration.

If you use Ghostty, run this from Ghostty so the VM recognizes it:

```bash
infocmp -x xterm-ghostty | limactl shell devbox tic -x -
```

Then open a shell in the VM:

```bash
limactl shell devbox
```

When you open a shell, ignore any "No such file or directory" message about a Mac folder.

Lima installs OpenCode when it creates the VM. **In the VM**, get this repo and
start OpenCode:

```bash
git clone https://github.com/nrdev0/lima-vm-configs.git ~/dev/lima-vm-configs
cd ~/dev/lima-vm-configs
opencode
```

In OpenCode, use `/connect` to sign in. Then send:

> Follow setup-prompt.md.

The agent writes its results to `~/agents/out/setup-report.md`, which you can
open on the Mac.

## Finish

1. **On the Mac**, set the VM's shell to `zsh` and restart it:

   ```bash
   limactl stop devbox
   limactl edit devbox --set '.user.shell = "/usr/bin/zsh"'
   limactl start devbox
   ```

   If `edit` offers to start the VM, say yes and skip the last command.

   `limactl shell` opens `bash` unless this is set, even though `zsh` is the
   login shell. It can't go in `devbox.yaml`, because `zsh` is not installed when
   Lima creates the VM. The restart also lets Docker work without `sudo`.

2. **In the VM**, sign in to GitHub and set your Git identity:

   ```bash
   gh auth login --hostname github.com --git-protocol https --web
   gh auth setup-git
   git config --global user.name "nrdev0"
   git config --global user.email "37969350+nrdev0@users.noreply.github.com"
   ```

   `gh` shows a one-time code. Open the link on the Mac and enter the code.

3. **In the VM**, check that Docker works without `sudo`:

   ```bash
   docker run --rm hello-world
   ```

## Optional: Rex server

[Rex](https://www.superlogical.com/rex/docs) is a terminal for the Mac that keeps
its sessions on a server. With the server in the VM, your terminals keep running
when you close the Mac app. OpenCode can also use Rex to open tabs, run commands,
and read your other Rex terminals.

Finish the main setup first. Then, **in the VM**, start OpenCode in this repo and
send:

> Follow rex-setup-prompt.md.

The agent writes its results to `~/agents/out/rex-setup-report.md`.

### Connect from the Mac

1. Install [Rex for Mac](https://www.superlogical.com/rex/download).

2. Add this line to the top of `~/.ssh/config`. Create the file if you don't have
   one. It lets SSH find the VM even if Lima changes its port:

   ```
   Include ~/.lima/*/ssh.config
   ```

3. Check that SSH can find Rex in the VM:

   ```bash
   ssh lima-devbox rex version
   ```

4. In Rex, choose **Add Remote Host…** and enter `ssh://lima-devbox`.

5. In a Rex terminal in the VM, start OpenCode as shown below and ask it to open a
   pane beside you. This checks that it can use Rex.

This works only from this Mac, because Lima's SSH port is not open to other
devices.

### Use OpenCode in Rex

In a Rex terminal, start OpenCode with its own server:

```bash
opencode --standalone
```

Plain `opencode` runs commands through a shared background service, which can't
tell which Rex terminal you are in. It can still use Rex, but you may need to name
the session, such as "open a tab in `my-session`".

With `--standalone`, closing the OpenCode window may stop any work in progress.
Closing the Rex app on the Mac does not.

### Restart, update, or remove

Stopping the VM or the Rex server ends the programs running in Rex. Your tabs and
folders come back, but OpenCode does not reopen by itself.

Rex does not update automatically. To update it, run this **in the VM**:

```bash
sudo apt update && sudo apt install --only-upgrade rex
```

The running server stays on the old version until you restart it, which ends the
programs running in Rex:

```bash
systemctl --user daemon-reload
systemctl --user restart rex.service
```

To remove Rex, run this **in the VM**:

```bash
rex skill remove
rex server uninstall
sudo apt remove rex
```

## Folders

| In the VM | On the Mac | Use |
| --- | --- | --- |
| `~/dev` | Not shared | Projects. Push to GitHub to keep them. |
| `~/agents/in` | `~/agents/in` | Files you give to agents. |
| `~/agents/out` | `~/agents/out` | Files agents give back. |

Agents can change or delete anything in `~/agents`, so keep only copies there
and no secrets.

**Deleting the VM deletes `~/dev`.** Push your work first.

## Shell settings

`~/.zshrc` and `~/.zshenv` in the VM load the files in
`~/dev/lima-vm-configs/dotfiles`, so keep this repo in that folder.

To change a setting, edit the file in `dotfiles/`, or run `git pull` to get
changes made elsewhere. Then run `exec zsh`. Put settings you don't want in the
repo in `~/.zshrc`.

The prompt's symbols need a [Nerd Font](https://www.nerdfonts.com/). Ghostty has
them built in. Other terminals need the font installed on the Mac.

## Daily use

Run these on the Mac.

| Task | Command |
| --- | --- |
| Open a shell | `limactl shell devbox` |
| Start or stop | `limactl start devbox` or `limactl stop devbox` |
| Change memory | `limactl stop devbox`, then `limactl edit devbox --memory 8` |
| Delete the VM | `limactl delete devbox` |

Web servers in the VM are available on the Mac at the same `localhost` port.
The VM cannot reach services on the Mac's `localhost`.

Lima copies `devbox.yaml` when it creates the VM. Later changes to the file only
affect new VMs.
