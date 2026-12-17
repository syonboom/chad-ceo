# Chad CEO

**Turn Claude Code from a polite assistant into a ruthless, benchmark-driven engineering manager.**

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange.svg)](https://docs.anthropic.com/en/docs/claude-code)

---

## Why Chad CEO?

Default Claude validates mediocre output, skips edge cases, and gives soft feedback. **Chad CEO** enforces strict quality gates across code, UI, automation, and media workflows—auditing output against hard benchmarks and generating high-precision fix prompts.

| Default Claude | Chad CEO Mode |
| :--- | :--- |
| "Looks good! Just a few minor suggestions..." | Flags every defect, ranks by severity, and rejects subpar work. |
| Writes generic boilerplate fixes. | Outputs copy-pasteable, zero-ambiguity directives. |
| Stops at "it works." | Pushes until it meets production-grade standards. |

---

## Installation

### macOS / Linux
```bash
git clone https://github.com/syonboom/chad-ceo.git ~/.claude/skills/chad-ceo
```

### Windows (PowerShell)
```powershell
git clone https://github.com/syonboom/chad-ceo.git "$env:USERPROFILE\.claude\skills\chad-ceo"
```

---

## Usage

Invoke it directly in any Claude Code session whenever you want an uncompromising audit:

```text
Chad CEO, audit this component for performance and layout bugs.
```

```text
Use chad-ceo to roast my current implementation plan and rewrite the weak steps.
```

### Supported Domains
* **Code & Architecture:** Refactoring, bug hunting, and strict PR-style reviews.
* **UI & Frontend:** Visual hierarchy, responsiveness, and polish checks.
* **Automation & Pipelines:** Edge-case stress testing and error-handling audits.
* **Creative & Media:** High-bar script, render, and workflow critiques.

---

## License

MIT © [syonboom](https://github.com/syonboom)
