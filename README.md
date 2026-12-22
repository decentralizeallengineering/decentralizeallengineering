# decentralizeallengineering

Small, tested tools for working with coding agents (Claude Code mostly), office files and a homelab LLM rig. Built while developing, used every day. Most are one standard-library Python package; all are Apache-2.0, have CI and a tagged release.

## Start here

| repo | what it does |
|---|---|
| [codeindex](https://github.com/decentralizeallengineering/codeindex) | Local code index for agents: where a symbol is defined, who calls it, which tests cover it. Skill plus MCP server. |
| [testsel](https://github.com/decentralizeallengineering/testsel) | Run only the tests a change can break; any doubt runs everything. 137 seeded faults, 0 missed. |
| [donegate](https://github.com/decentralizeallengineering/donegate) | Stop hook: no "done" unless a test ran after the last edit. |
| [zoomout](https://github.com/decentralizeallengineering/zoomout) | When an agent is stuck, restate the goal and choose: continue, pivot or simplify. |
| [pacekeeper](https://github.com/decentralizeallengineering/pacekeeper) | Claude Code usage pacing from the real 5h and 7d meters, plus tools for fewer turns and slower idle ticks. |

As Claude Code plugins:

    claude plugin marketplace add decentralizeallengineering/decentralizeallengineering
    claude plugin install codeindex@decentralizeallengineering
    claude plugin install zoomout@decentralizeallengineering

Everything else: the README of each repository has the install line. A tool in a folder installs with `pip install "git+https://github.com/decentralizeallengineering/<repo>#subdirectory=<folder>"`.

## Many agents

| repo | what it does |
|---|---|
| [fleetwarden](https://github.com/decentralizeallengineering/fleetwarden) | Hooks and a launcher: guards for rm, kill and endless waits, context limits per subagent, your own words pinned, cheaper subagents. |
| [supra-orchestrator](https://github.com/decentralizeallengineering/supra-orchestrator) | One orchestrator for many sessions: order ledger, handover, overdue asks, waste board, sessions back after a restart. |
| [landbot](https://github.com/decentralizeallengineering/landbot) | Local merge queue for agent branches: batch, gate, bisect, land. |
| [escalator](https://github.com/decentralizeallengineering/escalator) | Cheap-first patches: a local model drafts, a stronger model fixes on red. |

## Quality

| repo | what it does |
|---|---|
| [agent-evals](https://github.com/decentralizeallengineering/agent-evals) | Grade office files, web text and tool calls, make fake personal data and mine benchmark tasks. No model judge. |
| [freshlook](https://github.com/decentralizeallengineering/freshlook) | Independent audit of a repository by a clean agent that sees only code and intent; and a brainstorm with a scorer. |
| [anti-lobotomy](https://github.com/decentralizeallengineering/anti-lobotomy) | Audit a Claude Code setup for silent context loss, and pick the context window from measured cost. |

## Office files and machines

| repo | what it does |
|---|---|
| [officeops](https://github.com/decentralizeallengineering/officeops) | Excel, Word and PDF operations for tool calls, with JSON schemas and safe saves. |
| [llm-rig](https://github.com/decentralizeallengineering/llm-rig) | Local model servers in virtual machines, with GPU hand-off, leases, queues, model rollout and heat guards. |

Small tools that used to have their own repository now live in these, with their history. The old addresses are archived and point here.

Issues and pull requests are welcome on each repo. License: Apache-2.0.
