# 🏗️ Repo Builder — Protocolo `@arch` & Análise Incremental para Agentes de IA (`repo-builder` v1.1.2)

> [🇺🇸 Read in English](./README.md) | 🇧🇷 **Português (BR)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Version: 1.1.2](https://img.shields.io/badge/Version-1.1.2-cyan.svg)](./package.json)
[![Token Economy](https://img.shields.io/badge/Token_Savings-Up_to_90%25-emerald.svg)](#)
[![Ecossistema 5 Skills](https://img.shields.io/badge/Ecosystem-architect_%2B_builder_%2B_visualizer_%2B_refactor_%2B_security-purple.svg)](https://github.com/Leo-Cavalli/repo-visualizer)

**Economize até 90% de tokens de leitura, elimine a adivinhação arquitetural e ative análise incremental instantânea ao programar com IA.**  
O `repo-builder` é uma **Skill Open Source ultra-leve (~280 tokens)** para Agentes de IA (Google Antigravity, Gemini CLI, Claude Code, Cursor, Windsurf, Cline). Ele instrui a IA a anotar o código em tempo de escrita (*Write-Time*) com tags semânticas **`@arch:*`**, estado incremental **`@arch:status` (`pending` / `modified` → `read`)** e checagem de impacto transversal antes de alterar símbolos compartilhados.

---

## 🆕 Destaques (`v1.1.0` – `v1.1.2`)

- **⚡ Máquina de Estados Incremental (`@arch:status`):**
  | Estado | Quem define? | O que acontece no próximo `repo-visualizer`? |
  | :--- | :--- | :--- |
  | **`pending`** | `repo-builder` (ao criar código novo) | Analisa o novo elemento, atualiza o grafo e marca como `read`. |
  | **`modified`** | `repo-builder` (ao alterar código `read`) | Reanalisa **apenas** esse arquivo, recalcula conexões e marca como `read`. |
  | **`read`** | `repo-visualizer` (após ingestão) | **Cache Hit (`0ms`)!** Reaproveitado do cache (com verificação SHA-256). |
- **🔎 Análise de Impacto Transversal (`v1.1.2`):** antes de alterar assinaturas, contratos ou utilitários compartilhados, verifica todos os chamadores (via referências ou `.arch-visualizer/arch-data.json`) para evitar regressões silenciosas em outras telas.

---

## 🏷️ O Protocolo de Tags `@arch:*`

```typescript
/**
 * @arch:status pending
 * @arch:container Domain & Application Services (Backend) [TypeScript / OOP]
 * @arch:role adapter
 * @arch:tier 3
 * @arch:external Stripe Payment Gateway [REST API / Webhooks]
 * @arch:desc Processa cobranças de cartão e valida webhooks de pagamento via Stripe.
 */
export class StripeGatewayAdapter extends BaseEntity implements IPaymentGateway {
  // ...
}
```

Ou no formato **ultra-compacto de 1 linha (~18 tokens)**:
```typescript
/** @arch [status=pending, role=utility, container=backend, tier=3] Calcula imposto regional sobre pedidos. */
export function calculateOrderTax(subtotal: number): number { ... }
```

---

## 🚀 Como Instalar

```bash
# Via npx skills (Recomendado)
npx skills add Leo-Cavalli/repo-builder

# Ou via git clone
git clone https://github.com/Leo-Cavalli/repo-builder.git ~/.agents/skills/repo-builder
```

---

## 🤝 Ecossistema Completo de 5 Skills

1. **[`repo-architect`](https://github.com/Leo-Cavalli/repo-architect):** Prevenção, Deep Modules, `.arch-fitness.json`, `i18n`, `Security by Design` e Validador CLI Dual-Axis.
2. **`repo-builder`:** Indexação Write-Time (`@arch:*`), estado incremental e análise de impacto transversal.
3. **[`repo-visualizer`](https://github.com/Leo-Cavalli/repo-visualizer):** Dashboard bilíngue (`EN`/`PT-BR`) C4 (C1–C4), DER, UML, arc42/PDF + Gerador Standalone de Prompt LLM.
4. **[`repo-refactor`](https://github.com/Leo-Cavalli/repo-refactor):** Refatoração cirúrgica segura sob demanda em Ondas (`W0`–`W3`) com Testes de Caracterização e Fronteiras de Autonomia.
5. **[`repo-security`](https://github.com/Leo-Cavalli/repo-security):** Auditor autônomo OWASP Web/LLM/Supply-Chain sob demanda, Threat Modeling STRIDE e Prompt Standalone de Remediação.

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](./LICENSE).
