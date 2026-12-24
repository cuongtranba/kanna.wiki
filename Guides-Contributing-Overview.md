*How to contribute to Kanna.*

Kanna is an independent open-source project. PRs are welcome — see the guides below for the rules of the road.

- [Filing Issues](Guides-Contributing-Issues) — the bug and feature forms, and what makes an issue implementable
- [Architecture](Guides-Contributing-Architecture) — event sourcing, the IO seal, C3 docs
- [From send to "Starting..."](Guides-Contributing-Send-To-Starting) — the prompt-to-processing-row path and how to profile it
- [Pull Requests](Guides-Contributing-Pull-Requests) — where to open, how to target
- [Lint & Tests](Guides-Contributing-Lint-And-Tests) — CI gates
- [Dev Workflow](Guides-Contributing-Dev-Workflow) — local setup, worktrees, fast iteration
- [Secret Scanning](Guides-Contributing-Secret-Scanning) — gitleaks, the local hook, what to do after a leak
- [Releasing](Guides-Contributing-Releasing) — release-please, commit messages, recovering a failed publish

Agents read the short rule set in [`CLAUDE.md`](https://github.com/cuongtranba/kanna/blob/main/CLAUDE.md) and the skills under `.claude/skills/`; each rule is enforced by a gate whose error message explains the fix, and these pages give the longer background.
