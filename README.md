# Claude Code Founder Stack
**7 battle-tested skills for shipping production software with Claude Code**

These are the exact skills used to build and ship real products. Drop them into your `~/.claude/skills/` folder and Claude Code will use them automatically.

---

## What's included

### brutal-audit
Multi-pass quality audit across 5 dimensions: security, performance, code quality, UX/DX, and competitive analysis. Defaults to NEEDS WORK — no inflated scores. Use before any launch.

### ship
Full ship pipeline: pre-flight checks, commit, push, deploy, verify. Catches exposed secrets, console.logs, broken builds before they go live. Asks before each destructive step.

### gap-analysis
Two-phase workflow. Phase 1 finds every gap across features, security, performance, docs, tests, deployment, edge cases. Phase 2 fixes all critical issues immediately.

### code-review
Structured code review covering design system compliance, security, performance, and project conventions. Use on PRs or before merging.

### design-system-audit
Scans your codebase for design system violations — grid spacing, color tokens, existing components. Run before commits to keep UI consistent.

### security-check
Audits for exposed secrets, leaked implementation details, hardcoded credentials, client-side data exposure, CORS/CSP issues, input validation, and injection vectors.

### polish
Systematic optimization pass: dead code, bundle size, performance, security, accessibility, SEO, error handling, duplication, naming. Use when you want to know if something is truly production-ready.

---

## Installation

1. Copy any `.md` file to `~/.claude/skills/`
2. Claude Code picks them up automatically on next session
3. Trigger by name: "run brutal-audit", "ship it", "gap analysis", etc.

---

## Works with
Claude Code (any subscription), Claude Max, API

---

Built by theft.studio

## A task to try

Review a small release diff and identify the first user action likely to expose a regression.

Open [code-review.md](code-review.md).
