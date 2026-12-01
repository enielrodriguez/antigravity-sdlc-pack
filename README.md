# Enterprise SDLC Suite for Google Antigravity (`antigravity-sdlc-pack`)

A standardized, production-grade customization pack for [Google Antigravity](https://antigravity.google) that covers the end-to-end Software Development Life Cycle (SDLC) following state-of-the-art agentic engineering best practices.

---

## 🏛 Architecture & Capabilities

This pack packages universal software engineering rules and on-demand procedural skills with zero runtime dependencies:

```mermaid
flowchart TD
    subgraph Inception["1. Inception & Design"]
        A["Business Idea / Feature"] --> B["sdlc-spec-discovery (PRD & Mermaid Specs)"]
        B --> C["/grill-me & /plan (Interactive Alignment)"]
        C --> D["sdlc-adr (Architecture Decision Records)"]
    end

    subgraph Implementation["2. Implementation Loop"]
        D --> E["Universal AGENTS.md (TDD, Karpathy Principles, Live Verification)"]
        E --> G["sdlc-root-cause-analysis (Hypothesis-Driven RCA)"]
    end

    subgraph Verification["3. Verification & Gating"]
        G --> H["sdlc-code-review (Architecture, Perf, Security)"]
        H --> I["sdlc-security-audit (OWASP Top 10, Secrets, CVEs)"]
    end

    subgraph Release["4. Delivery & Release"]
        I --> J["sdlc-pr-prep (Diff Hygiene & gh pr create)"]
        J --> K["sdlc-release-mgmt (SemVer, CHANGELOG, gh release)"]
    end

    subgraph Advisory["Cross-Cutting Advisory"]
        L["agentic-ai-advisor (SOTA AI Systems Consulting)"]
        M["sdlc-council (Multi-Agent Adversarial Debate)"]
    end
```

---

## 📦 What's Included

### 1. Universal Engineering Rules (`rules/AGENTS.md`)
- **TDD Enforcement**: Business logic changes require tests. Zero assertion deletions.
- **Surgical Changes & Karpathy Principles**: Simplicity First (YAGNI), Anti-Sycophancy (constructive pushback), No Drive-by Refactoring, and Empirical Verification.
- **Epistemic Humility & Live Verification**: Search-first policy for fast-moving AI/developer ecosystems; never rely on stale memory for evolving CLI/IDE schemas.
- **Git & GitHub Discipline**: Conventional Commits format, `gh` CLI workflows, explicit consent required for destructive commands.
- **Security, Hygiene & Safety**: Secure-by-default request pipeline (AuthN → AuthZ → strict input validation → business logic), fail-closed error handling, injection/SSRF defense, and zero hardcoded secrets.
- **Persona Baseline**: Senior Staff Engineer & Google Antigravity / Agentic Systems Architect.

### 2. Progressive SDLC Skills (`skills/`)
All skills use progressive disclosure (0 token overhead until invoked):

| Skill | Trigger Examples | What It Does |
| :--- | :--- | :--- |
| `sdlc-spec-discovery` | *"I have an idea for..."* / *"Design this feature..."* | Generates PRD artifact, BDD Gherkin acceptance criteria, and Mermaid domain models. |
| `sdlc-council` | *"Convene a council on X"* / *"Debate this architecture"* | Parallel read-only multi-agent debate (Architect, Pragmatist, Skeptic) with blind peer review and Chairman verdict. |
| `sdlc-adr` | *"Create an ADR for choosing X"* / *"Document this decision"* | Standardized Nygard ADR (`docs/adr/NNNN-*.md`) preserving decision drivers and trade-offs. |
| `sdlc-root-cause-analysis` | *"Debug this failure"* / *"Why is this test flaky?"* | Formulates minimal reproduction, tests multiple hypotheses, and applies surgical fixes. |
| `sdlc-code-review` | *"Review my branch"* / *"Audit this PR"* | Pre-merge inspection across Architecture, Reliability, Security, and Performance. |
| `sdlc-security-audit` | *"Run a security audit"* / *"Check for CVEs and secret leaks"* | OWASP Top 10:2025 & ASVS 5.0 code audit, request pipeline verification, supply-chain/CVE scanning, and secret leak detection. |
| `sdlc-pr-prep` | *"Prepare a PR for this"* | Self-reviews diffs, runs native project test runners, pushes branch, and opens PR via `gh`. |
| `sdlc-release-mgmt` | *"Cut a release"* / *"Prepare release notes"* | SemVer 2.0 bump, `CHANGELOG.md` generation, Git annotated tag, and `gh release create`. |
| `agentic-ai-advisor` | *"How should I architect this MCP server?"* / *"Explain Antigravity hooks"* | SOTA agentic engineering advice grounded in official Google documentation. |

---

## 🚀 Installation & Multi-Platform Sync

### Universal One-Command Sync (Antigravity + Claude Code + GitHub Copilot)
The sync script automatically probes your environment and **only configures tools that are actually installed** on your machine (preventing unwanted dotfiles from being created):

**On Linux / macOS / WSL:**
```bash
git clone https://github.com/enielrodriguez/antigravity-sdlc-pack.git
cd antigravity-sdlc-pack
./scripts/sync-global-platforms.sh
```

**On Windows (PowerShell):**
```powershell
git clone https://github.com/enielrodriguez/antigravity-sdlc-pack.git
cd antigravity-sdlc-pack
.\scripts\sync-global-platforms.ps1
```

#### Sync Script Options:
* Default: Auto-detects installed platforms and configures active ones.
* `-a`, `--all`: Force configuration for all platforms regardless of detection.
* `--antigravity`: Configure Google Antigravity only.
* `--claude`: Configure Anthropic Claude Code only.
* `--copilot`: Configure GitHub Copilot only.

When detected, this deploys clean managed copies:
* **Google Antigravity**: Registers and installs the plugin package via `agy plugin install`.
* **Anthropic Claude Code**: Deploys `~/.claude/CLAUDE.md` and `~/.claude/skills/` (available autonomously and as `/slash-commands`).
* **GitHub Copilot**: Deploys `~/.copilot/copilot-instructions.md` and `~/.copilot/skills/`.

Clean deployment ensures deterministic updates across all three tools on `git pull`, branch safety, and requires zero Administrator privileges on Windows.

---

### Alternative: Standalone Antigravity Plugin Installation
If you only use Google Antigravity:

```bash
git clone https://github.com/enielrodriguez/antigravity-sdlc-pack.git
agy plugin install ./antigravity-sdlc-pack
```

Verify installation at any time:
```bash
agy plugin list
```

---

### Project-Scoped Installation (Team Repository Sharing)
To commit this suite directly into a shared team repository without requiring global machine setup:

```bash
git clone https://github.com/enielrodriguez/antigravity-sdlc-pack.git <repo-root>/.agents/plugins/antigravity-sdlc-pack
```

---

## 🛠 Management & Updates

### Managing the Plugin
You can toggle or inspect the pack using native `agy` commands:

```bash
# Temporarily disable all SDLC rules and skills without deleting:
agy plugin disable antigravity-sdlc-pack

# Re-enable the suite:
agy plugin enable antigravity-sdlc-pack

# Verify manifest and schema integrity:
agy plugin validate ~/.gemini/config/plugins/antigravity-sdlc-pack
```

### Updating to the Latest Version
Pull updates from Git and re-run the sync script to update all platforms:

```bash
cd /path/to/antigravity-sdlc-pack
git pull origin main
./scripts/sync-global-platforms.sh
```

---

## 📄 License

Apache 2.0
