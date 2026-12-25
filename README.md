# Lima VM configs

A general development VM for an Apple Silicon Mac, run with
[Lima](https://lima-vm.io/) and set up by an AI agent.

| File | Purpose |
| --- | --- |
| `dev.yaml` | Lima config: Ubuntu 26.04, 4 CPUs, 6 GiB memory, 100 GiB disk. |
| `setup-prompt.md` | Tells the agent what to install and check inside the VM. |

## Create the VM

Requires Lima 2.3 or later.

**On the Mac:**

```bash
mkdir -p ~/agents/in ~/agents/out
git clone https://github.com/nrdev0/lima-vm-configs.git
cd lima-vm-configs
limactl start --name=dev dev.yaml
limactl shell dev
```

If Lima asks, choose to proceed with the current configuration. When you open a
shell, ignore any "No such file or directory" message about a Mac folder.

**In the VM**, install OpenCode and get this repo:

```bash
curl -fsSL https://opencode.ai/install | bash
git clone https://github.com/nrdev0/lima-vm-configs.git ~/dev/lima-vm-configs
cd ~/dev/lima-vm-configs
~/.opencode/bin/opencode
```

In OpenCode, use `/connect` to sign in. Then send:

> Follow setup-prompt.md.

The agent writes its results to `~/agents/out/setup-report.md`, which you can
open on the Mac.

## Finish

1. **On the Mac**, restart the VM so that Docker works without `sudo`:

   ```bash
   limactl restart dev
   ```

2. If you use Ghostty, run this **on the Mac**, from Ghostty, to copy its
   terminal settings:

   ```bash
   infocmp -x xterm-ghostty | limactl shell dev tic -x -
   ```

3. **In the VM**, sign in to GitHub and set your Git identity:

   ```bash
   gh auth login
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   docker run --rm hello-world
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

## Daily use

Run these on the Mac.

| Task | Command |
| --- | --- |
| Open a shell | `limactl shell dev` |
| Start or stop | `limactl start dev` or `limactl stop dev` |
| Change memory | `limactl stop dev`, then `limactl edit dev --memory 8` |
| Delete the VM | `limactl delete dev` |

Web servers in the VM are available on the Mac at the same `localhost` port.
The VM cannot reach services on the Mac's `localhost`.

Lima copies `dev.yaml` when it creates the VM. Later changes to the file only
affect new VMs.
