# proofgauge

**Free, MIT-licensed tools you can check for yourself.** We build small offline-first HTML tools and developer verification utilities. Each one states what it checks, what it does not check, and links to the test runs and reports behind its claims, so you can re-run them instead of taking our word for it.

[Project home](https://proofgauge.github.io/) · [X: @proofgauge](https://x.com/proofgauge) · No account, API key or paid service is needed to use any of the tools below.

## How we build with Grok Bot

All proofgauge tools are built with **Grok Bot**, xAI's AI assistant, working in its own Linux workspace.

- **Grok Bot does:** writing the code, the automated tests and GitHub Actions CI, the READMEs and beginner guides, and running the verification checks and audits linked below.
- **The owner (a person) does:** deciding what to build, writing the first specification where there is one, and reviewing and approving each step before anything is published. Nothing is published without that approval.
- **What the tools themselves use:** no AI API and no model calls at run time. Results come from fixed rules and real browser or CLI runs.

Each project README has a short "Grok Bot scope" note with the exact split for that project.

## Flagship projects

| Project | What it does | Verification you can open | Known limits |
|---|---|---|---|
| [**grok-receipts**](https://github.com/proofgauge/grok-receipts) (v0.2.0) | Checks whether the quotes and numbers in an AI research report really appear in the saved source pages, with fixed rules (same input, same result). Python standard library only. | [Demo ledger](https://github.com/proofgauge/grok-receipts/blob/main/examples/grok-docs/receipts/ledger.md) on a sample report about Grok's docs with 2 planted errors: 7 OK, 2 MISMATCH (both planted errors caught), 1 CHECK BY HAND, 1 NOT FOUND. [CI: tests and Action self-test](https://github.com/proofgauge/grok-receipts/actions) | Does not judge whether a source is right. Paraphrases go to a person (CHECK BY HAND). Numbers written as words are not matched. |
| [**agent-noentry**](https://github.com/proofgauge/agent-noentry) (v0.1.1) | One offline HTML file that finds secret files (`.env`, keys, credentials) in a project and generates "do not read" settings for Grok Build, Claude Code and Codex. | [Real-agent checks](https://github.com/proofgauge/agent-noentry/blob/main/docs/unverified.md) on Linux with fake secrets: Grok Build 1.0.106 Strict blocked every read we tried of 6 fake secret files (without the settings, Grok read all 6); codex-cli 0.176.0 profile denied reads, including from Python. 36 unit + 13 browser tests; [CI on Linux and Windows](https://github.com/proofgauge/agent-noentry/actions) | Grok Build *Basic* does not stop scripts the agent runs (Python, Node, `source`). Claude Code was not run. macOS and Windows agent behavior not checked. |
| [**offline-proof**](https://github.com/proofgauge/offline-proof) | Opens a local HTML file or local web app in real Chromium, runs it normally and with the network off, and reports every outside request attempt: PASS / FAIL / INCONCLUSIVE. Guided mode for beginners, CLI and CI for developers. | [Audit reports](https://github.com/proofgauge/offline-proof/tree/main/reports) for 11 of our own HTML files: 11 PASS, plus one INCONCLUSIVE save step that is reported as not verified. [Planted-fault control](https://github.com/proofgauge/offline-proof/blob/main/reports/planted-control.txt): all 27 planted faults in 9 tools were caught; in agent-noentry's 2 files the planted stylesheet was caught, while planted inline scripts were stopped by the page's own CSP and only noted. 42 tests; [CI on Ubuntu, Windows, macOS](https://github.com/proofgauge/offline-proof/actions) | Chromium only. Code paths not exercised by a scenario are not seen. Faults in inline scripts blocked by a page's own CSP are noted, not failed. Not on npm yet. |
| [**xai-docs-watch**](https://github.com/proofgauge/xai-docs-watch) | A weekly, dated record of the public Grok / xAI docs: what numbers and limits changed since last week, and where two pages may disagree (flagged for a human, never called "wrong"). | [Baseline report 2026-12-07](https://github.com/proofgauge/xai-docs-watch/blob/main/reports/2026-12-07.md): 39 of 39 pages reached, 1,129 facts extracted, 0 possible inconsistencies among 63 comparable attributes. [CI](https://github.com/proofgauge/xai-docs-watch/actions) | Only the baseline exists so far; the first scheduled weekly run is Monday 2026-12-14 (00:00 UTC). Reads numbers, not meaning. Not affiliated with xAI. |

## Our own testing vs. outside use

- The offline-proof audits were run **by us on our own proofgauge tools** (internal testing). The agent-noentry checks used our own test folders with fake secrets, and its usability trial used scripted, simulated personas, not real people.
- We do **not** claim outside users, customers, sponsors or adoption. If that changes, we will link to the evidence.

## Other tools

More free tools, mostly offline Japanese notebooks for taxes and family paperwork, are listed on [proofgauge.github.io](https://proofgauge.github.io/).

## Disclaimer

Everything here is provided "as is" under the MIT License, without warranty. Nothing is absolute: technology, APIs, AI agents and the rules our tools are based on can change. You use the tools at your own risk, and the authors accept no liability for any damage or claims, including leaked API keys or other secrets. proofgauge is not affiliated with or endorsed by xAI, Anthropic or OpenAI.
