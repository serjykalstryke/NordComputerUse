# Nord Computer Use

**Authorized graphical interaction for intelligent software.**

Nord Computer Use provides a graphical interaction interface
for automation tools and intelligent agents operating within
the NordOS desktop environment.

It is not itself an artificial intelligence model or assistant.

## Current foundation

The existing implementation is a Rust-based Model Context
Protocol server communicating over standard input and output.

It provides authorized agents with graphical observation,
pointer interaction and keyboard interaction through
supported compositor protocols.

The compositor requests user consent and can revoke the
agent's control.

## Design principles

- AI-native, never AI-forced.
- Explicit authorization for graphical interaction.
- User-visible automation activity.
- Revocable access.
- Minimal necessary privileges.
- Conventional graphical computing remains independently usable.

## Architecture

Nord Computer Use is intended to participate in NordOS's
application execution and resource mediation architecture.

Automation clients should receive explicitly authorized
capabilities rather than unrestricted access to user data
or privileged operating-system services.

Graphical interaction complements structured system APIs;
it does not replace them.

## Development status

The current implementation retains inherited Cutefish
compositor protocols, executable names and installation
requirements.

Nord-specific authorization, execution identities and
service integration remain development objectives.

## Roadmap

- Integrate Nord application execution identities.
- Establish Nord-owned automation interfaces.
- Strengthen permission scope and revocation.
- Integrate user-visible activity controls.
- Support multiple compatible automation clients.
- Validate interaction with isolated application environments.

## Existing implementation reference

The following documentation describes the inherited
implementation. Commands, executable names, screenshots,
dependencies and installation paths have not yet been
fully migrated to Nord identities.

Use an isolated development environment when testing
system integration or installation instructions.


An MCP server that lets agent apps see the Cutefish desktop and use its
pointer and keyboard, once the user allows it. It speaks MCP over stdio and
drives cutefish-compositor's `cutefish_computer_control_v1` and
`ext_image_copy_capture`; the compositor asks the user for consent and can
stop the agent at any time.

## Dependencies

Rust (edition 2021) and the crates in `Cargo.toml`. `.cargo/config.toml`
builds offline against the Debian packages:

```shell
sudo apt install rustc cargo librust-wayland-client-dev librust-wayland-scanner-dev \
  librust-wayland-protocols-dev librust-wayland-backend-dev librust-serde-json-dev \
  librust-png-dev librust-jpeg-encoder-dev librust-base64-dev librust-bitflags-dev \
  librust-libc-dev librust-memmap2-dev
```

## Build

```shell
cargo build --release
```

## Install

```shell
sudo install -m 755 target/release/cutefish-computer-use /usr/bin/
```

The compositor only trusts the server at `/usr/bin/cutefish-computer-use`.

## Use

Add it to an agent app as a stdio MCP server, for example:

```shell
claude mcp add cutefish -- /usr/bin/cutefish-computer-use
```

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Related Nord projects

- [NordOS](https://github.com/serjykalstryke/NordOS)
- [Nord Toolkit](https://github.com/serjykalstryke/NordToolkit)
- [Nord Framework](https://github.com/serjykalstryke/NordFramework)

Original upstream history, copyright notices and
applicable licensing requirements are retained.
