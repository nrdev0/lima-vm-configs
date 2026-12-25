# Lima VM configs

My [Lima](https://lima-vm.io/) virtual machine configurations and notes.

## Layout

| Path | Contents |
| --- | --- |
| `vms/<name>/lima.yaml` | Lima configuration for one VM. |
| `vms/<name>/README.md` | Notes for that VM: purpose, setup steps, and quirks. |
| `notes/` | General Lima notes that are not specific to one VM. |

## Common commands

Run these on the host, from the root of this repository.

| Task | Command |
| --- | --- |
| Check a configuration | `limactl validate vms/<name>/lima.yaml` |
| Create and start a VM | `limactl start --name=<name> vms/<name>/lima.yaml` |
| List VMs | `limactl list` |
| Open a shell | `limactl shell <name>` |
| Stop a VM | `limactl stop <name>` |
| Delete a VM and its disk | `limactl delete <name>` |

Lima copies the configuration when it creates a VM. Later changes in this
repository do not affect existing VMs. Use `limactl edit <name>` to change one,
then copy the change back here.

## License

[MIT](LICENSE)
