# simshot plugin

Drive iPhone, iPad and iPhone Duo simulators on Ubuntu, from Claude Code.
This plugin installs the **simshot MCP server** (`simshot mcp`) plus a
`simshot` skill that teaches Claude the CLI loop (snapshot → tap/type →
screenshot).

MCP tools include `snapshot`, `tap`, `type`, `scroll`, `swipe`, `press`,
`launch`, `terminate`, `install`, `uninstall`, `apps`, `open_url`,
`wait_for`, `screenshot` and `boot`, plus `fold`, `unfold` and `hinge` for
the Duo, and `display` on `screenshot` and `tap` (1 = outer, 2 = inner).
Actions answer with the screen that follows, so Claude sees the result of
each step without asking again.

## Requirements (read before installing)

This plugin is a **control surface, not the simulator itself**. It only works
on a machine where SimShot is already installed:

- **Ubuntu 24.04 on x86-64** (8+ CPUs, 16 GB RAM, 60 GB free disk).
- The `simshot` binary, **on PATH** — it lives at `~/.local/bin/simshot` and
  is not on the default PATH in non-interactive shells, so add it:
  `export PATH=$HOME/.local/bin:$PATH`. If the MCP server fails to start,
  this is the first thing to check (`which simshot`).
- The **x86Sim runtime**: `simshot setup` downloads Apple's iOS 27.2 runtime
  (~8.3 GB down, ~27 GB unpacked) and creates the first phone. One setup
  covers iPhone and iPad; the Duo may need its own runtime build.
- **GPU optional, CPU fallback**: on a host with an NVIDIA GPU the simulator
  renders through Metal-over-Vulkan (`simshot up --gpu auto` is the default);
  without one it renders on Mesa's CPU driver (lavapipe) — slower, same
  screens. "No Mac, no GPU" means no GPU is *required*.
- **At least one device** created with `simshot setup -d NAME --model "MODEL"`
  (e.g. `-d p --model "iPhone 17 Pro"`, `-d ipad --model "iPad Pro
  (12.9-inch) (6th generation)"`, `-d duo --model "iPhone Duo"`).

Install SimShot first if you have not:

```bash
curl -fsSL https://raw.githubusercontent.com/kareem-g/SimShot/main/install.sh | bash
simshot setup      # once, about half an hour
simshot up         # boot it
simshot snapshot
```

Full docs: https://github.com/kareem-g/SimShot

## Install this plugin

```bash
claude plugin marketplace add kareem-g/simshot-marketplace
claude plugin install simshot@simshot
```

Or inside Claude Code: `/plugin marketplace add kareem-g/simshot-marketplace`,
then `/plugin install simshot@simshot`.

Verify with `/mcp` — the server appears as `plugin:simshot:simshot`.

## Device selection

An MCP server started without a device silently drives the default phone.
Select the device on every call (`simshot -d ipad <command>`) or set it once:

```bash
export SIMSHOT_DEVICE=ipad   # honored by all subcommands, including `mcp`
```

## Troubleshooting

- **MCP server won't start / `simshot: command not found`** — `~/.local/bin`
  is not on PATH in the shell Claude Code launches from. Export it as above.
- **`simshot doctor`** says what is missing when a setup or a boot fails.
- **Never run `simshot -d NAME up` twice concurrently** — the second run
  restarts the boot.
- **Duo inner display**: captures at 2007×2853 but shows only its own
  "Activate Display" screen on the shared runtime; `snapshot` fails on the
  Duo. Point taps and screenshots work. See `docs/DUO.md` in the SimShot repo.

## Version

Plugin version tracks the SimShot release it was written against: **0.2.0**.
Bump `version` in `.claude-plugin/plugin.json` when the plugin changes;
users only receive an update when the version changes.
