# 📐 Immo-Boussole Documentation & AI Contribution Standards

This document establishes the official standards for writing, organizing, translating, and maintaining documentation across all repositories and the central wiki in the **Immo-Boussole** organization.

---

## 🎯 Core Principles

1. **English as Primary Truth**: All features, guides, and specifications must be authored in English first (`README.md`, `<Topic>-EN.md`).
2. **Synchronous French Parity**: All public and user-facing documentation must have an accurate French counterpart (`README.fr.md`, `<Topic>-FR.md`) updated within the same task or pull request.
3. **Internal Technical Specs**: Developer architecture documents (`.ai/`), AI rule files (`.agents/rules/`), and code comments are kept in English only.
4. **Text-First Focus**: Focus on complete, clear, and well-structured text, markdown tables, and mermaid diagrams. Avoid requiring manual screenshots for initial documentation passes.
5. **Organization Namespace**: Always use `https://github.com/Immo-Boussole/<repo>` across all markdown links, badges, and code snippets.

---

## 📁 Repository Documentation Matrix

| Repository | User Documentation | Developer Specs | AI Agent Rules |
|---|---|---|---|
| **immo-boussole** | `README.md`, `README.fr.md`, `TRANSLATING.md` | `.ai/ADR.md`, `.ai/CONTEXT.md`, `.ai/DESIGN.md`, `.ai/ROADMAP.md`, `.ai/TECH_STACK.md`, `.ai/TESTING.md` | `AGENTS.md`, `.agents/rules/` |
| **immo-boussole-extension** | `README.md`, `README.fr.md`, `TRANSLATING.md`, `PRIVACY.md`, `PRIVACY.fr.md`, `TERMS.md`, `TERMS.fr.md`, `docs/STORE_PUBLISHING_SETUP.md` | Code docstrings, TypeScript types | `AGENTS.md`, `.agents/rules/` |
| **immo-boussole-orchestrator** | `README.md`, `README.fr.md`, `IMPLEMENTATION_PLAN.md` | Code docstrings, Python type hints | `AGENTS.md`, `.agents/rules/` |
| **immo-boussole.wiki** | Central Wiki (`*-EN.md`, `*-FR.md`, `Home.md`, `_Sidebar.md`) | — | `AGENTS.md`, `.agents/rules/` |

---

## 🧭 Standard Cross-Repository Navigation Banner

Every repository `README.md` and `README.fr.md` must include this standardized banner directly below the main title and badge rows:

```markdown
> 🧭 **Immo-Boussole Organization**: [Core Web App](https://github.com/Immo-Boussole/immo-boussole) • [WebExtension](https://github.com/Immo-Boussole/immo-boussole-extension) • [Orchestrator](https://github.com/Immo-Boussole/immo-boussole-orchestrator) • [Central Wiki](https://github.com/Immo-Boussole/immo-boussole/wiki)
```

In French (`README.fr.md`):

```markdown
> 🧭 **Organisation Immo-Boussole** : [Application Web](https://github.com/Immo-Boussole/immo-boussole) • [Extension Web](https://github.com/Immo-Boussole/immo-boussole-extension) • [Orchestrateur](https://github.com/Immo-Boussole/immo-boussole-orchestrator) • [Wiki Central](https://github.com/Immo-Boussole/immo-boussole/wiki)
```

---

## 📑 Wiki Structure & Page Conventions

1. **Paired Filenames**:
   - English: `<Topic-Name>-EN.md`
   - French: `<Topic-Name>-FR.md`
2. **Wiki Link Syntax**:
   - English: `[Link Title](<Topic-Name>-EN)`
   - French: `[Titre du lien](<Topic-Name>-FR)`
3. **Navigation Updates**:
   - Whenever a new guide is added, update both `Home.md` and `_Sidebar.md` with links under the appropriate language section.

---

## 🤖 AI Agent Workflow for Documentation

When implementing new features or making architectural changes:
1. Identify all repositories and documentation affected.
2. Update the English documentation (`README.md`, wiki guides, `.ai/` docs).
3. Translate and synchronize the French counterparts (`README.fr.md`, wiki `-FR` guides).
4. Verify cross-links and commit all changes using English Conventional Commits.
