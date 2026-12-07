# First Passage

Research and operation of automated futures strategies for prop-firm accounts:
**generate → evaluate → deploy → measure → update**.

| Read | For |
|---|---|
| [STATE.md](STATE.md) | Current goal, live obligations, open decisions |
| [AGENTS.md](AGENTS.md) | Hard rules for money, data and credentials; how agents work here |
| [REPO_MAP.md](REPO_MAP.md) | Where the code lives |
| [scripts/README.md](scripts/README.md) | Launcher, checks and hooks |

## Read-only NinjaTrader MCP server

[`ops/nt_readonly_mcp.py`](ops/nt_readonly_mcp.py) is a stdio MCP server, standard
library only, that lets a coding agent read the log, trace and journal files
NinjaTrader 8 writes to disk. It opens files for reading and does nothing else: no
network, no NinjaTrader API, no orders. Every path is confined to a configured
directory, and it returns only the fields named in an allow-list kept outside the
repository, with every value masked by a second list as a backup.

| Read | For |
|---|---|
| [ops/README.md](ops/README.md#read-only-ninjatrader-mcp-nt_readonly_mcppy) | The five tools, the allow-list format, what it refuses, how to register it |
| [tests/ops/test_nt_readonly_mcp.py](tests/ops/test_nt_readonly_mcp.py) | Its tests, on synthetic files: `python -m pytest tests/ops/test_nt_readonly_mcp.py -q` |

Vendor data, Pine sources and executable ports of locked strategies are private,
hash-pinned inputs and are not in this public repository.

History before the 2026-11 governance cut (ADRs, briefs, notes, plans) is in git
at main commit `f2c4ae3`; older private history is in `first-passage-archive`.
