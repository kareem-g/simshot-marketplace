# simshot marketplace

A Claude Code plugin marketplace for **SimShot** — iPhone, iPad and iPhone
Duo simulators on Ubuntu, with agent-ready MCP control. Built for App Store
screenshots.

This repository is the distribution channel for the SimShot plugin. The
simulator itself lives in https://github.com/kareem-g/SimShot — this repo
only lists the plugin and where to fetch it.

## Add the marketplace and install SimShot

In your shell:

```bash
claude plugin marketplace add kareem-g/simshot-marketplace
claude plugin install simshot@simshot
```

Or inside Claude Code:

```
/plugin marketplace add kareem-g/simshot-marketplace
/plugin install simshot@simshot
```

Verify with `/mcp` — the server appears as `plugin:simshot:simshot`.

## What's in it

| Plugin | What it installs |
| --- | --- |
| `simshot` (`plugins/simshot/`) | The `simshot` MCP server (stdio, `simshot mcp`) + the `simshot` skill (CLI loop: snapshot → tap/type → screenshot). |

## Requirements

The plugin only works on a machine where SimShot is already installed — it
is a control surface, not the simulator:

- Ubuntu 24.04 on x86-64 (8+ CPUs, 16 GB RAM, 60 GB free disk).
- `simshot` binary on PATH (`~/.local/bin/simshot`; add
  `export PATH=$HOME/.local/bin:$PATH`).
- `simshot setup` run once (x86Sim + Apple's iOS 27.2 runtime, ~8.3 GB down /
  ~27 GB unpacked) and at least one device created.
- GPU optional: NVIDIA GPU renders through Metal-over-Vulkan; without one it
  falls back to Mesa's CPU driver (lavapipe).

Install SimShot first if you have not:

```bash
curl -fsSL https://raw.githubusercontent.com/kareem-g/SimShot/main/install.sh | bash
simshot setup
```

Full requirements and troubleshooting are in
[`plugins/simshot/README.md`](plugins/simshot/README.md) and in the
[SimShot README](https://github.com/kareem-g/SimShot).

## Updates

Bump `version` in `plugins/simshot/.claude-plugin/plugin.json` for each
release — users only receive an update when the version changes. Then:

```bash
claude plugin marketplace update simshot
```

## Layout

```
.
├── .claude-plugin/
│   └── marketplace.json        # catalog: name `simshot`, owner kareem-g
└── plugins/
    └── simshot/
        ├── .claude-plugin/
        │   └── plugin.json     # manifest: name, version 0.2.0, metadata
        ├── .mcp.json           # MCP server: stdio `simshot mcp`
        ├── README.md
        └── skills/simshot/SKILL.md
```

Format reference: [Claude Code marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)
and [Publish and distribute a plugin](https://code.claude.com/docs/en/plugins/publish).
