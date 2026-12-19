# DNCoin NG

A desktop node, wallet and BlockDAG visualizer for DNCoin (`DNC`). Forked from
[kaspa-ng](https://github.com/aspectron/kaspa-ng).

It embeds the DNCoin node and wallet from the
[DNCoin core fork](https://github.com/syetynavestioxoto-sudo/dncoin), so it uses
`dnc:` addresses, DNCoin ports (mainnet gRPC 26110), 1 BPS parameters, and the
DNCoin genesis.

## Features

- Embedded DNCoin p2p node
- DNCoin wallet (CLI-compatible keys and addresses)
- BlockDAG visualizer
- Remote node connectivity

## Building

Dependencies on the `kaspa-*` crates point to the DNCoin core fork's `dncoin`
branch. You need a normal Rust toolchain (see the core repo for details).

On Linux you may need:

```bash
sudo apt-get install libglib2.0-dev libatk1.0-dev libgtk-3-dev librust-atk-dev
```

```bash
cargo build --release
```

## Run

```bash
cargo run --release --bin kaspa-ng
```

Use a `dnc:` receive address. To connect to an external node, point it at a
DNCoin gRPC endpoint (default mainnet port 26110).

## Note

This fork was adapted from the `sigma` branch of the Kaspa ecosystem. It now
tracks the DNCoin core fork; if upstream APIs drift, patch the small compatibility
shim in `core/src/network.rs`.
