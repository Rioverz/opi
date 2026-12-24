# Install OPI

OPI (Open Probe Interface) 0.10.0 installs on Linux on x86_64 (aarch64 is planned). One install puts four programs in
`~/.opi/bin`, all from one release and at one version: `opi-hub`, the hub at the centre of OPI;
`opi-probe-rs-worker`, the hub's probe worker; `opi`, the command line interface (package opi-cli); and
`opi-mcp`, the MCP server for AI agents.

## Requirements

- `curl` or `wget`
- `sha256sum` (coreutils), `shasum -a 256` (perl) or `openssl`. With none of them the installer stops and installs nothing.

## Install

Latest release:

```sh
curl -fsSL https://rioverz.com/opi/install.sh | sh
```

A fixed version, for CI and scripts (pin a version, never latest):

```sh
curl -fsSL https://github.com/Rioverz/opi/releases/download/v0.10.0/install.sh | sh
```

The installer adds `~/.opi/bin` to your `PATH` through your shell profile; open a new shell, then check the install:

```sh
opi doctor
```

## USB probe access (Linux)

Plug in your probe and run `opi doctor`. If doctor says this user cannot open the probe, an admin runs the
commands it prints: they write the udev rule to `/etc/udev/rules.d/60-opi.rules`, then run
`sudo udevadm control --reload` and `sudo udevadm trigger`. Unplug and replug the probe, then run `opi doctor`
again.

A user at the desktop seat needs nothing more. A user on SSH, or a service user, also joins the `plugdev` group
(`sudo usermod -aG plugdev <user>`) and logs in again, as doctor says.

## First run

With a probe plugged in and the udev rule in place, these steps take you from the install to a first flash and a live
log. The commands are the ones in the
[Quick start in opi-cli](https://github.com/Rioverz/opi-cli/blob/main/README.md#quick-start),
which owns the list; go there for more commands and for GDB.

`opi doctor` shows whether the hub sees your probe. It prints what it found, with advice when something fails. A
working probe gives `OPI setup: ready` and a `Probe:` line for it. When no probe can be used, doctor exits 4 and its
lines say why.

Then list the probes, attach to your board, flash an image, read its log and close the session. With more than one
probe attached, opi-cli asks which to use at a terminal, or exits 2 and lists them in a script; `--probe` picks one.

```sh
opi probe list
opi session attach --target STM32F072RB
opi flash program app.elf
opi rtt --elf app.elf
opi session detach
```

- The hub starts on the first command that needs it.
- `STM32F072RB` is an example target name. Use the name of your chip.
- `--elf` lets `opi rtt` find the RTT control block from the image. Ctrl-C ends the reader.
- The firmware must contain SEGGER RTT. With no `_SEGGER_RTT` symbol in the image, `opi rtt --elf` refuses it and
  exits 2. For C firmware, SEGGER's [RTT sources](https://github.com/SEGGERMicro/RTT) add it.
- The shipped udev rule covers ST-LINK probes and the Raspberry Pi Debug Probe only. Any other probe needs a rule of
  your own; see
  [Supported hardware](https://github.com/Rioverz/opi-cli/blob/main/README.md#supported-hardware) in opi-cli.

### AI agents

To let an AI agent flash and read from your board, name the full path of `opi-mcp`, such as `/home/you/.opi/bin/opi-mcp`
(MCP clients do not expand `~`), as a stdio server in the agent's MCP
configuration and pass `--allow-read` with your build output folder. opi-mcp does not start the hub, so start it first
with `opi hub start`. With no `--allow-read` folder the server reads
no file. The entry itself is in
[Connect a client](https://github.com/Rioverz/opi-mcp/blob/main/README.md#connect-a-client) in opi-mcp.

## What is verified

The installer always checks each archive against its checksum.

To check a downloaded archive or `install.sh` against the release it came from, use gh 2.81.0 or later and that
release's tag:

```sh
gh release verify-asset v0.10.0 opi-hub-x86_64-unknown-linux-gnu.tar.xz -R Rioverz/opi
gh release verify-asset v0.10.0 install.sh -R Rioverz/opi
```

`gh release verify-asset` needs a GitHub login (`gh auth login`, or a token in `GH_TOKEN`).
The installer's own checksum check needs none.

The install script itself is not signed, and a script piped straight into `sh` is not verified.

## Update

Run the install command again. It stops a running hub first (`opi hub stop`) and refuses while sessions are open:
end them, or stop the hub yourself, and run it again. Then run `opi doctor`, which also starts the hub again.
Your configuration is kept.

If no hub is running but the stop step still fails, run the installer with `OPI_INSTALL_SKIP_HUB_STOP=1`:

```sh
curl -fsSL https://rioverz.com/opi/install.sh | OPI_INSTALL_SKIP_HUB_STOP=1 sh
```

## Roll back

Run an older release's versioned install command, for example
`curl -fsSL https://github.com/Rioverz/opi/releases/download/v<older>/install.sh | sh`. Your configuration is kept; a
downgrade works only when the older version can read the existing configuration.

## Uninstall

1. Stop the hub: `opi hub stop`. If sessions are open it lists them and asks before closing them; `--yes` skips the
   question. If it says no hub is running but one is, run it from a shell like the one that started the hub (see Known
   limits).
2. Remove the programs. The installer puts nothing in `~/.opi` except `bin`, which holds the four programs and the
   `env` and `env.fish` helper scripts:

   ```sh
   rm -r ~/.opi/bin
   rmdir ~/.opi
   ```

3. Remove the install receipts, one per package. They are in `$XDG_CONFIG_HOME` if you set it, otherwise in
   `~/.config`:

   ```sh
   rm "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-cli/opi-cli-receipt.json
   rm "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-hub/opi-hub-receipt.json
   rm "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-probe-rs-worker/opi-probe-rs-worker-receipt.json
   rm "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-mcp/opi-mcp-receipt.json
   rmdir "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-cli "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-hub
   rmdir "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-probe-rs-worker "${XDG_CONFIG_HOME:-$HOME/.config}"/opi-mcp
   ```

4. Remove the `PATH` line. Find it with:

   ```sh
   grep -n '\.opi/bin/env' ~/.profile ~/.bashrc ~/.bash_profile ~/.bash_login ~/.zshrc ~/.zshenv 2>/dev/null
   ```

   Delete each line it prints: `. "$HOME/.opi/bin/env"`. If you set `ZDOTDIR`, look for the zsh files there. The
   installer creates `~/.zshrc` when it is missing, so it may be left empty; remove it if you did not have one. Also
   remove the four fish files `~/.config/fish/conf.d/opi-cli.env.fish`, `opi-hub.env.fish`,
   `opi-probe-rs-worker.env.fish` and `opi-mcp.env.fish`. The installer writes them for every user, always under
   `$HOME/.config`. An install run with `INSTALLER_NO_MODIFY_PATH=1`, or with `~/.opi/bin` already on your `PATH`,
   edited none of these files. Open a new shell afterwards; a running shell keeps its old `PATH`.
5. If an admin installed the udev rule, they remove it and reload the rules:

   ```sh
   sudo rm /etc/udev/rules.d/60-opi.rules
   sudo udevadm control --reload
   sudo udevadm trigger
   ```

   Leave your `plugdev` membership alone; other probe tools may rely on it.
6. If you added `opi-mcp` to an AI agent's MCP configuration, remove that entry.

Steps 1 to 6 leave your data. To remove it too, delete these folders (skip any that do not exist):

- `${XDG_STATE_HOME:-$HOME/.local/state}/opi-hub`: the hub's keys, state and logs.
- `${XDG_DATA_HOME:-$HOME/.local/share}/opi`: your own target definitions, in its `targets` folder. If you set
  `OPI_HUB_USER_TARGET_DIR`, your target definitions are in that folder.
- `$XDG_RUNTIME_DIR/opi-hub`, when `XDG_RUNTIME_DIR` is set: the hub's run files, including its access key. Without
  `XDG_RUNTIME_DIR` they are in the state folder's `run` folder.

The state folder also holds the keys you saved with `opi hub trust`. Once the state folder is gone, the next hub makes
a new key, and every client that trusted the old one must run `opi hub trust` again. If you started the hub with
`OPI_HUB_DATA_DIR`, its run and state folders are under that path. The keys you saved with `opi hub trust` are still in
the default state folder above.

## Known limits

- Start and stop the hub from the same kind of shell. A shell with `XDG_RUNTIME_DIR` set and a shell without it look
  for the hub in different run folders. If `opi hub stop` finds no hub, run it from a shell like the one that started
  the hub.

## Windows and macOS

Not in 0.10.0.
