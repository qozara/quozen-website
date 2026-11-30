# AGENTS.md — AI Coding Agent Guidelines (`quozen-website`)

This document defines operational guidelines and verification invariants for AI coding agents working on **`quozen-website`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Static Marketing Site Hygiene, Accessibility & Security**:
   - Keep `index.html` minimal, responsive, WCAG 2.2 accessible, and free of unverified third-party tracking scripts or untrusted DOM injection.
   - Preserve `CNAME` (`quozen.qozara.org`) and `LICENSE` untouched unless explicitly requested.

2. **GitFlow Branching & Protected `main` Policy**:
   - Never commit or push directly to `main`; use `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>` and open a Pull Request.

3. **Zero Workstation Path / Artifact Leakage**:
   - Never commit `.DS_Store`, `.env*`, or absolute local workstation paths (OS user home directories or `file:///`).

---

## Verification Command Registry

```bash
# Deterministic SDLC quality gates (branch, path/artifact leaks, gitleaks, semgrep)
~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"
```

---

## Key File Map

| Component | File Path |
| :--- | :--- |
| Main Landing Page | `index.html` |
| Custom Domain CNAME | `CNAME` |
