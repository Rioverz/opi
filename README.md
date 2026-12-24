<p align="center"><img src="assets/opi-logo.png" alt="opi" width="360"></p>

# OPI

OPI (Open Probe Interface) is an open stack for debugging and testing microcontroller targets from a host computer.
At its centre is opi-hub, a background service that owns the debug probes and runs every target operation through
a supervised worker built on opi-engine, the debug engine listed under Parts below. Clients talk to the hub over a
local WebSocket JSON-RPC API.

[![version](https://img.shields.io/github/v/release/Rioverz/opi?label=version)](https://github.com/Rioverz/opi/releases)
[![licence](https://img.shields.io/badge/licence-Apache--2.0-blue)](LICENSE)

This repository ties the parts together as Git submodules.

## Parts

| Repository | What it is |
|---|---|
| [opi-hub](opi-hub) | The service. A loopback JSON-RPC API; each probe session runs in its own worker process. |
| [opi-cli](opi-cli) | The command-line interface, typed `opi`: probes, sessions, flash, debug, RTT. |
| [opi-mcp](opi-mcp) | An MCP server that lets an AI agent use the hub. |
| [opi-engine](https://github.com/Rioverz/opi-engine) | Our fork of [probe-rs](https://github.com/probe-rs/probe-rs), which the hub pins by revision. Apache-2.0 OR MIT. |

## Install

0.10.0 ships for Linux on x86_64; aarch64 is planned. The installer puts `opi`, `opi-hub`, its probe worker and
`opi-mcp` in `~/.opi/bin`:

    curl -fsSL https://rioverz.com/opi/install.sh | sh

The install command uses `curl` (the install page also allows `wget`). A minimal system may lack `curl` and
CA certificates, so install both first.

The [install page](install/README.md) has the pinned-version command for CI, how the download is checked, and how
to update and uninstall. A probe needs a udev rule before a normal user can open it; `opi doctor` prints the
rule and the commands that install it.

There is no release build for Windows or macOS in 0.10.0.

## First run

Connect a probe and a board. With more than one probe attached, opi-cli asks which to use at a terminal, or exits 2
and lists them in a script; `--probe` picks one. Then:

    opi doctor                                # starts the hub and reports what it finds
    opi session attach --target STM32F072RB
    opi flash program app.elf
    opi rtt --elf app.elf                     # the board's RTT log; Ctrl-C to stop
    opi session detach
    opi hub stop

`STM32F072RB` is an example target name. `app.elf` stands for your own firmware image; `opi rtt` needs SEGGER RTT in
it. `opi doctor` exits 4 when no probe can be used, and its lines say why. To let an AI agent use
the same hub, add `opi-mcp` to your MCP client:
see [opi-mcp](opi-mcp).

## Supported hardware

The hub reaches the chips and probes that its pinned opi-engine revision supports, plus chips described by a user
target file. OPI keeps no chip list of its own.

OPI should work with any Arm Cortex-M chip that [probe-rs supports](https://probe.rs/targets/) as of version 0.32,
the one OPI ships. The boards below are the ones we tested this release on; they are what we ran, not a limit.
They cover Arm Cortex-M0, M0+, M4, M7 and M33 cores.

| Board | Chip | Core | Probe | Wire |
|---|---|---|---|---|
| NUCLEO-F072RB | STM32F072RB | Cortex-M0 | on-board ST-LINK/V2-1 | SWD |
| Blue Pill | STM32F030C8 | Cortex-M0 | ST-LINK V2 | SWD (not flashed) |
| NUCLEO-G071RB | STM32G071RB | Cortex-M0+ | on-board ST-LINK/V2-1 | SWD |
| NUCLEO-G474RE | STM32G474RE | Cortex-M4 | on-board STLINK-V3 | SWD |
| NUCLEO-F446RE | STM32F446RE | Cortex-M4 | our in-house CMSIS-DAP probe | JTAG, 1 MHz |
| NUCLEO-H755ZI-Q | STM32H755ZI | Cortex-M7 (the M4 core is not driven) | on-board STLINK-V3 | SWD |
| STM32H743 development board | STM32H743 | Cortex-M7 | our in-house CMSIS-DAP probe | JTAG, 1, 4 and 12 MHz |
| Custom STM32H743VI board | STM32H743VI | Cortex-M7 | Raspberry Pi Debug Probe | SWD |
| NUCLEO-U575ZI-Q | STM32U575ZI | Cortex-M33 | on-board STLINK-V3 | SWD |

No commercial probe has been tested on JTAG yet.

SEGGER is a trademark of SEGGER Microcontroller GmbH. STM32 and STM32 Nucleo are trademarks of
STMicroelectronics International N.V. Arm and Cortex are registered trademarks of Arm Limited (or its subsidiaries)
in the US and/or elsewhere. Raspberry Pi is a trademark of Raspberry Pi Ltd. OPI is not affiliated with, endorsed
by or sponsored by any of these companies. The names appear only to say which hardware works with OPI.

## Known limits

See "Known limits" in the [opi-cli README](opi-cli#known-limits).

## Build from source

    git clone --recurse-submodules https://github.com/Rioverz/opi
    cd opi/opi-hub && cargo build --release --locked
    cd ../opi-cli  && cargo build --release --locked
    cd ../opi-mcp  && cargo build --release --locked

Each repository pins its Rust toolchain in `rust-toolchain.toml`. opi-cli and opi-mcp build against the hub
revision pinned in their own `Cargo.toml`, not against the submodule checkout, so run a hub built from that same
revision with them.

To build 0.10.0 from source, use the `main` branch of each repository. The 0.10.0 release binaries are unaffected.

## Contributing

This repository holds the docs and links to the parts. Please open issues and pull requests in the repository
they concern: [opi-hub](https://github.com/Rioverz/opi-hub), [opi-cli](https://github.com/Rioverz/opi-cli) or
[opi-mcp](https://github.com/Rioverz/opi-mcp). Each one's `CONTRIBUTING.md` says how.

## Licence

Apache-2.0; see [LICENSE](LICENSE). Each repository lists its third-party licences.
