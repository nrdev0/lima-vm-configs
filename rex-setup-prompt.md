# Rex server setup prompt

This is an optional step. You are adding a [Rex](https://www.superlogical.com/rex/docs)
server to a VM that `setup-prompt.md` has already set up. You are running inside
the VM as a regular user with passwordless `sudo`. Bring the VM to the state
below, check it, and write a report.

The user connects with Rex for Mac over SSH. OpenCode can control Rex through
Rex's agent skill.

## Rules

- Follow the "Rules" in `setup-prompt.md`. Rex is the only thing to install. Its
  docs also mention a `rex-archive-keyring` package, which is fine if apt adds it.
- Read the current [Linux install](https://www.superlogical.com/rex/docs/linux/installation.md)
  and [agent skill](https://www.superlogical.com/rex/docs/automate/agent-skill.md)
  docs first. If they no longer match this prompt, stop and tell the user.
- If a Rex server is already running, do not stop or restart it. That ends every
  program in its sessions. Say in the report if it needs a restart.
- Do not turn on Tailscale, pairing, or any network listener. SSH is the only
  way in.

## Required state

### Rex

- `rex` comes from Rex's official apt repository, on the `stable` channel.
  Ubuntu has an unrelated package also named `rex`, so check where it came from.
- To install it, download the script to `/tmp/opencode`, run it with `--dry-run`,
  and check that it only adds Rex's repository, key, and apt pin, and installs
  `rex`. Then run it:

  ```bash
  curl -fsSL https://pkgs.superlogical.com/rex/install.sh -o /tmp/opencode/rex-install.sh
  sh /tmp/opencode/rex-install.sh --dry-run
  sh /tmp/opencode/rex-install.sh
  ```

- There is only one `rex` on the `PATH`.

### Server

- The user's personal server starts at boot. Set it up with `rex server install`,
  without `sudo` or `--user`.
- The shared server and login server stay off.

### Agent skill

- OpenCode has Rex's skill. Preview the change, then make it:

  ```bash
  rex skill setup --agent opencode --dry-run
  rex skill setup --agent opencode
  ```

- Do not set up other agents, or use `--force` to replace an existing skill.

## Checks

Run every check and record the real output. Use a new `zsh` login shell.

1. Run `rex version` and `which -a rex`. Only `/usr/bin/rex` should be listed.
   `/bin/rex` is the same file, so it is fine too.
2. Run `apt-cache policy rex`. The installed version should come from
   `pkgs.superlogical.com`.
3. Run `systemctl --user is-enabled rex.socket` and
   `loginctl show-user "$USER" -p Linger`. They should print `enabled` and
   `Linger=yes`.
4. Run a command in a test session, then remove the session. It should print
   `0`:

   ```bash
   id=$(rex new setup-check)
   rex run --session "$id" --wait -- true; echo $?
   rex kill "$id"
   ```

5. Run `rex server status`. It should show a running server, with the same
   version as `rex version`.
6. Run
   `systemctl is-enabled rex.service rex.socket rex-login-server.service rex-login-server.socket`.
   All four should print `disabled`.
7. Run `sudo ss -tlnp`. Rex should not be listed.
8. Run `env -i HOME="$HOME" PATH=/usr/bin:/bin zsh -c 'command -v rex'`. It
   should print a path, because SSH connections need to find `rex`.
9. Run `rex skill status`. OpenCode's skill should be `current`. Its hook is
   `unsupported`, which is expected.
10. Run `systemctl --failed` and `systemctl --user --failed`.
11. Run `git status --short` in this repo. It should print the same as before you
    started.

## Report

Write `~/agents/out/rex-setup-report.md` with:

- The result of each check, marked pass or fail.
- What you installed, with versions and sources.
- Files you created or changed, including those the installer and
  `rex skill setup` wrote.
- Problems, workarounds, and anything the user still needs to do.

Then give the user a short summary and remind them to do the "Connect from the
Mac" steps in `README.md`.
