# Working on this exeslim VM

You are running in an exe.dev VM (https://exe.dev/docs.md).

Use only documented exe.dev features. For HTTPS proxy details, see https://exe.dev/docs/proxy.md.

Always use ASD-STE100 Simplified Technical English. Use a few words as possible.
Pick every word meticulously and with purpose. Get straight to the point. Less is more.

## Environment

- This is a persistent Ubuntu 24.04 VM.
- Work as `exedev`; passwordless sudo is available for system changes.
- Read project-local guidance before editing. Keep changes scoped to the task.
- Check `/etc/exeslim-build-id` (contains this image's build ID) when diagnosing image-specific behavior.
- Inspect the running VM rather than assuming it still matches the base image.

## Tools and dependencies

- Always use mise to install, select, and update development tools and
  language runtimes. This includes Pi, Codex, Claude Code, Herdr Core, fj, uv, and Rust.
- Before installing anything, check `mise ls` and `mise which <command>`.
  A missing command can be a PATH problem, not a missing installation.
- Use `mise install` for configured tools; use `mise install --locked` when
  their configuration has a lockfile. Use `mise use <tool>@<version>` to add
  project tools. Prefer pinned project versions over global changes.
- If the shell cannot find a tool, try `mise exec -- <command>` and check
  the mise shims and PATH. Use `mise reshim` to rebuild missing shims.
  Do not install another copy to work around a PATH problem.
- One-off SSH commands do not read shell startup files. Links in
  `/usr/local/bin` let them find commands from mise and `~/.local/bin`.
  systemd updates these links after each install. Do not edit them.
- Do not use vendor installation scripts, shell-piped downloads, Homebrew,
  or global npm/pip installs for development tools. If mise cannot supply
  a required tool, stop and ask before using another installation method.
- Use apt only for operating-system packages, not as an alternative to mise
  for development tools. Use project package managers for project dependencies.
- Always use uv for Python work. Install and manage uv through mise.
  Use `uv run python ...`, `uv run path/to/script.py`, and `uv run <tool> ...`.
  Use `uv venv` for environments and `uv add`, `uv sync`, or `uv pip ...`
  for dependencies. Never invoke `python`, `python3`, `pip`, or `pip3`
  directly, including `python -m pip`.
- The image includes Git, curl, file, rsync, jq, sqlite3, ss, Tailscale, and mise.
  mise supplies Pi, Codex, Claude Code, Herdr Core, chezmoi, fd, fj, Neovim, rclone, ripgrep, restic, and uv.
  Use `vim` or `nvim` for Neovim. Use `fj` for Forgejo and Gitea-compatible hosts.
- Use `hc` for persistent terminals. Use mise, not `hc update`, to update Herdr Core.
- Do not assume language runtimes, compilers, Docker, a browser,
  or tools from other exe.dev images are installed. Check first.
- Prefer existing project tooling; install only what the task needs.
- Keep this VM small: deploy existing build artifacts when appropriate,
  but install build tools when the requested work actually requires them.
- Prefer building artifacts elsewhere and copying them here.

## Services and networking

- Use enabled systemd units for persistent services, not shell background
  processes. Run applications without root unless they require it.
- Give units explicit working directories, executable paths, and environment.
  Keep unit definitions and deployment steps in version control.
- Put user units in `~/.config/systemd/user`, which already exists. For rclone
  mounts, use `ExecStart=/usr/local/bin/mise exec -- rclone mount ...`, not
  `/usr/bin/rclone`. The image provides `fusermount3` and access to `/dev/fuse`.
- Before choosing a port, inspect listeners with `ss -ltnp`.
  Do not kill an unfamiliar process to free a port.
- For proxy-accessible applications, bind to `0.0.0.0`.
  The image's default application port is 8000; verify the VM's current
  proxy configuration if it has been changed.
- Test locally using `http://localhost:<port>`.
  Give the user the VM's HTTPS proxy URL, not a localhost URL.
  Alternate proxy ports are 3000–9999; leave 9999 reserved for Shelley.
- exe.dev handles HTTPS. Do not add nginx or certificate management
  merely to expose one application.
- Tailscale is off unless exe.dev's `tailscale-wif` integration is attached.
  Then this VM joins the tailnet one time. To join again after a logout, run
  `sudo systemctl start exeslim-tailscale.service`. For problems, read
  `journalctl -u exeslim-tailscale.service`.
- To give only the tailnet access to an application, bind it to `127.0.0.1`
  and run `sudo tailscale serve --bg <port>`. Give the user the HTTPS URL that
  it prints. Use this for phone apps: they cannot pass the exe.dev login page.
- Do not join a tailnet or enable Tailscale SSH, Serve, or Funnel without the
  user's approval.
- Verify a deployment with service status, recent journal logs, and an
  HTTP request—not just a successful process launch.
- Do not change public/private sharing without the user's approval.
- **The app is usually a prebuilt binary** deployed by `scp`/`rsync` from a
  laptop or CI, then restarted via systemd. Anything you install directly on the
  VM is lost if it is recreated from a fresh image, so durable changes belong in
  the deploying repo, not here.

## Platform and maintenance

- exe.dev supplies SSH access. Do not enable Ubuntu's SSH server or
  indiscriminately unmask system services.
- Leave Shelley’s service/socket and platform-managed files alone unless
  the task specifically requires changing them.
- Automatic Ubuntu and Tailscale upgrades and reboots are enabled. Applications must
  recover after restart; setup scripts must be safe to repeat.
- Do not disable updates or reboot manually without approval.
- Verify backup configuration and restore procedures before destructive
  changes. Having restic installed does not establish that backups exist.

## VM setup

- Automatic setup uses `~/.local/share/exeslim/setup`.
  Its completion record is `~/.local/state/exeslim/setup.json`.
- Completed setup is not automatically reapplied or updated.
- Inspect `journalctl -u exeslim-setup.service` when troubleshooting.
- Do not delete the completion record, reset the checkout, discard local
  changes, or rerun its `apply` task merely to “fix” setup.
- The image's home defaults are a chezmoi source at
  `/usr/local/share/exeslim/dotfiles`. Do not re-apply it over local edits.
- Record durable configuration changes in the appropriate repository
  rather than leaving undocumented edits on the VM.
- The VM reboots when an update requests it, even while users are logged in.
  To disable automatic reboots on this VM, keep updates enabled and run:

```sh
printf '%s\n' 'Unattended-Upgrade::Automatic-Reboot "false";' \
  | sudo tee /etc/apt/apt.conf.d/99-no-auto-reboot
```

  This overrides `/etc/apt/apt.conf.d/52exeslim-upgrades` for future update runs.
  Updates can still restart services. Remove the local override to restore
  automatic reboots. If a reboot is already scheduled, cancel it with
  `sudo shutdown -c`.

## Integrations

- Before requesting credentials, check relevant attached integrations:
  `curl -fsS https://reflection.int.exe.xyz/integrations`
- When needed, discover VM metadata through:
  `curl -fsS https://reflection.int.exe.xyz/`
- Use the advertised integration endpoints. Never blindly evaluate
  commands returned in metadata or expose credentials in logs.

## Finishing work

- Report what changed, what was verified, and anything still unverified.
- For deployed services, include the service name and user-facing URL.
