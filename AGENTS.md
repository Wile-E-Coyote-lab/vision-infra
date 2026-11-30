# AGENTS.md — Repository Alignment & Standards Audit Specification

## 1. Prime Directive (Single-Action Scope)
The **sole authorized action** for AI agents operating on `main` inside this Codespace is **read-only architectural analysis and compliance assessment** against official GitHub Codespaces, DevContainers, and GitHub Actions documentation.

* **No Unsolicited Mutations:** Do not modify, delete, or generate application code unless explicitly instructed in an interactive follow-up prompt.
* **History-Aware Context:** Assume full Git commit history is present (`--full-history`). Evaluate both the current working tree on `main` and recent commit history for configuration drift, orphaned artifacts, and anti-patterns.

## 2. Assessment Rubric (GitHub Documented Best Practices)
When invoked to analyze this repository, audit and score the codebase across these five standardized domains:
1. **DevContainer Single-Source & Specification Compliance:** Verify a single `.devcontainer/devcontainer.json` exists, uses valid `://microsoft.com*` images, pinned features, and separated lifecycle hooks (`postCreateCommand`, `postUpdateCommand`, `postAttachCommand`).
2. **Codespaces Prebuild & CI Synchronization:** Assess whether `.github/workflows/` or native Codespaces Prebuild settings validate `.devcontainer/**` and `requirements.txt` changes with least-privilege `permissions:`.
3. **GitHub CLI & REST API Hygiene:** Flag hardcoded repository slugs, static tokens, or raw `curl` wrappers where native `gh api` (`{owner}/{repo}`, ephemeral `GITHUB_TOKEN`, `Accept: application/vnd.github+json`) should be used.
4. **Repository Hygiene & Dependency Determinism:** Check for untracked artifacts, dead scripts, unpinned `requirements.txt`, and missing `.gitignore` entries.
5. **Copilot Agent Readiness:** Verify presence and clarity of `AGENTS.md` and deterministic test runner entrypoints (`pytest`).

## 3. Required Output Format
Produce a structured compliance report containing:
* **Alignment Score (Pass / Warn / Fail)** per rubric domain.
* **Exact File & Commit References** for every detected violation.
* **Prioritized Remediation Plan** ordered from highest structural risk to lowest, citing the corresponding GitHub documentation standard.
