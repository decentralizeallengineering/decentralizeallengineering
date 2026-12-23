![decentralizeallengineering](docs/hero.gif)

Tools for coding agents, office files and local model servers. Mostly Python, standard library where possible, Apache-2.0.

| To do this | Use | Note |
|---|---|---|
| Stop an agent from saying done without a test | [donegate](https://github.com/decentralizeallengineering/donegate) | a hook in one session |
| Run only the tests a change can affect | [testsel](https://github.com/decentralizeallengineering/testsel) | works alone or as the gate of landbot |
| Merge many branches on one machine | [landbot](https://github.com/decentralizeallengineering/landbot) | the merge queue; it does not write code |
| Let a cheap model try first | [escalator](https://github.com/decentralizeallengineering/escalator) | writes the code; you merge it |
| Check files, texts and tool calls an agent produced | [agent-evals](https://github.com/decentralizeallengineering/agent-evals) | programs, no model |
| Find definitions, callers and tests | [codeindex](https://github.com/decentralizeallengineering/codeindex) | no model, no network |
| Stop dangerous commands and endless waits | [fleetwarden](https://github.com/decentralizeallengineering/fleetwarden) | rules inside each session |
| Keep orders and evidence for several sessions | [supra-orchestrator](https://github.com/decentralizeallengineering/supra-orchestrator) | files across sessions |
| Get a stuck agent to reconsider | [zoomout](https://github.com/decentralizeallengineering/zoomout) | the same agent, new view |
| Get an independent audit of a repository | [freshlook](https://github.com/decentralizeallengineering/freshlook) | a new agent, no history |
| See and plan Claude Code usage | [pacekeeper](https://github.com/decentralizeallengineering/pacekeeper) | usage meters |
| Find settings that limit an agent | [anti-lobotomy](https://github.com/decentralizeallengineering/anti-lobotomy) | configuration and transcripts |
| Edit Excel, Word and PDF files from tool calls | [officeops](https://github.com/decentralizeallengineering/officeops) | makes the files; agent-evals checks them |
| Run local model servers and share the GPUs | [llm-rig](https://github.com/decentralizeallengineering/llm-rig) | machines, not agents |
| Stop new subagents from reading again what earlier ones found | [decaying-context-marketplace](https://github.com/decentralizeallengineering/decaying-context-marketplace) | codeindex says where code is; this keeps the command that works, the limit, the trap |
| Check that what you ship starts and works for a stranger | [productwalk](https://github.com/decentralizeallengineering/productwalk) | agent-evals checks files; this checks a running product |
| Give many checkable tasks, or steps that depend on each other, to many agents | [swarmboard](https://github.com/decentralizeallengineering/swarmboard) | escalator takes one task; landbot merges branches that already exist |
| Make one GPU kernel of vLLM faster on your own card | [kerneltune](https://github.com/decentralizeallengineering/kerneltune) | llm-rig shares and guards the cards; this times one kernel |

## Install

`codeindex` and `zoomout` are Claude Code plugins:

    claude plugin marketplace add decentralizeallengineering/decentralizeallengineering
    claude plugin install codeindex@decentralizeallengineering
    claude plugin install zoomout@decentralizeallengineering

The others: see the install section of each page.

## Notes

- Every repository has automatic tests.
- No telemetry. Tools that call a model call the one you configure.
- Faults: open an issue on the repository. Security problems: use "Report a vulnerability" on its Security tab.
