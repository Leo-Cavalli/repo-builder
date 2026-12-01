# 🏗️ Repo Builder — Write-Time `@arch` Metadata & Incremental Sync Protocol (`repo-builder` v1.1.2)

> 🇺🇸 **English** | [🇧🇷 Leia em Português](./README.pt-BR.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Version: 1.1.2](https://img.shields.io/badge/Version-1.1.2-cyan.svg)](./package.json)
[![Token Economy](https://img.shields.io/badge/Token_Savings-Up_to_90%25-emerald.svg)](#)
[![5-Skill Ecosystem](https://img.shields.io/badge/Ecosystem-architect_%2B_builder_%2B_visualizer_%2B_refactor_%2B_security-purple.svg)](https://github.com/Leo-Cavalli/repo-visualizer)

**Cut up to 90% of context-reading tokens, eliminate architectural guesswork, and enable instant incremental code auditing with AI.**  
`repo-builder` is an **ultra-lightweight Open Source Skill (~280 tokens)** for AI Agents (Google Antigravity, Gemini CLI, Claude Code, Cursor, Windsurf, Cline). It instructs the AI to annotate source files at **Write-Time** with semantic **`@arch:*`** comments, incremental dirty-bit state **`@arch:status` (`pending` / `modified` → `read`)**, and transversal impact checks before editing shared symbols.

---

## 🆕 Highlights (`v1.1.0` – `v1.1.2`)

- **⚡ Incremental Dirty-Bit State Machine (`@arch:status`):**
  | Status | Set by | Next `repo-visualizer` run |
  | :--- | :--- | :--- |
  | **`pending`** | `repo-builder` (on new code) | Parses new element, updates graph, flips tag to `read`. |
  | **`modified`** | `repo-builder` (on edited `read` code) | Re-parses **only** that file, updates edges, flips tag to `read`. |
  | **`read`** | `repo-visualizer` (after ingestion) | **Cache Hit (`0ms`)!** Reused from cache (with SHA-256 tamper check). |
- **🔎 Transversal Impact Analysis (`v1.1.2`):** before changing shared contracts, utilities, or domain rules, the agent checks all callers (via references or `.arch-visualizer/arch-data.json`) so silent regressions never slip into other screens.

---

## 🏷️ The `@arch:*` Annotation Protocol

```typescript
/**
 * @arch:status pending
 * @arch:container Domain & Application Services (Backend) [TypeScript / OOP]
 * @arch:role adapter
 * @arch:tier 3
 * @arch:external Stripe Payment Gateway [REST API / Webhooks]
 * @arch:desc Processes credit card charges and validates Stripe webhooks.
 */
export class StripeGatewayAdapter extends BaseEntity implements IPaymentGateway {
  // ...
}
```

Or the **1-line ultra-compact format (~18 tokens)**:
```typescript
/** @arch [status=pending, role=utility, container=backend, tier=3] Calculates regional order tax. */
export function calculateOrderTax(subtotal: number): number { ... }
```

*(Works in TypeScript, JavaScript, Python `#`, Prisma `///`, SQL `--`, Java, and C#.)*

---

## 🚀 Installation

### Option 1: Via `npx skills` (Recommended)
```bash
npx skills add Leo-Cavalli/repo-builder
```

### Option 2: Via `git clone`
```bash
# Google Antigravity / Cursor / Windsurf / standard .agents
git clone https://github.com/Leo-Cavalli/repo-builder.git ~/.agents/skills/repo-builder

# Gemini CLI
git clone https://github.com/Leo-Cavalli/repo-builder.git ~/.gemini/skills/repo-builder
```

---

## 🤝 The 5-Skill Ecosystem

1. **[`repo-architect`](https://github.com/Leo-Cavalli/repo-architect):** Preventive Clean Architecture, Deep Modules, `.arch-fitness.json`, `i18n`, `Security by Design` & Dual-Axis CLI.
2. **`repo-builder`:** Write-time `@arch:*` indexing, incremental state & transversal impact checks.
3. **[`repo-visualizer`](https://github.com/Leo-Cavalli/repo-visualizer):** Bilingual (`EN`/`PT-BR`) C4 (C1–C4), ERD, UML, arc42/PDF Dashboard + standalone LLM Prompt Builder.
4. **[`repo-refactor`](https://github.com/Leo-Cavalli/repo-refactor):** On-demand surgical refactoring in Risk Waves (`W0`–`W3`) with Characterization Tests & Autonomy Boundaries.
5. **[`repo-security`](https://github.com/Leo-Cavalli/repo-security):** On-demand autonomous OWASP Web/LLM/Supply-Chain auditor, STRIDE Threat Modeling & Standalone Remediation Prompt.

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](./LICENSE).
