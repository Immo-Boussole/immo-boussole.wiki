# General Guidelines for AI Agents (Immo-Boussole Wiki)

This document centralizes all mandatory rules and best practices for any AI agent working on this wiki repository (`immo-boussole.wiki`).

---

## 1. Bilingual Architecture & File Pairing

- **Strict File Pairing**: Every topic must exist in both English (`<Topic>-EN.md`) and French (`<Topic>-FR.md`).
- **English First**: When adding or revising content, write or update the English version first, then immediately translate the French counterpart with identical technical accuracy and formatting.
- **Index & Sidebar Integrity**:
  - `Home.md` must present a balanced bilingual index linking to all guides.
  - `_Sidebar.md` must list every guide under both `#### 🇬🇧 English` and `#### 🇫🇷 Français` sections.
  - Use GitHub Wiki markdown link syntax `[Label](Page-Name)`.

---

## 2. Organization Consistency & Cross-Repo Alignment

- **Central Knowledge Base**: This wiki serves as the documentation hub for all 3 software repositories:
  - `immo-boussole` (Core App)
  - `immo-boussole-extension` (Browser Extension)
  - `immo-boussole-orchestrator` (Multi-Instance Manager)
- **Organization Namespace**: All GitHub links must use `https://github.com/Immo-Boussole/<repo>`.
- **Text & Structure Focus**: Focus on clear text, code blocks, tables, and mermaid diagrams. Avoid requiring manual screenshots.
- **Detailed Reference**: See [.agents/rules/documentation_and_i18n.md](.agents/rules/documentation_and_i18n.md).

---

## 3. Git Commit Message Format

- Always provide a concise, clear Git commit message in **English** adhering to the **Conventional Commits** standard (e.g. `docs(wiki): add orchestrator deployment guide`, `docs(i18n): update French proxy documentation`).

---

## 4. Response Formatting & Step Progress Tracking

- **Standardized Step Headers**: Every multi-step response or status update must begin with a Level 3 heading adhering to `### [X/Y] [EMOJI] [Descriptive Step Title]` (single square bracket pair around the fraction, e.g. `### [1/5] ...`, never double brackets like `[[1]/[5]]`).
- **Technology & Action Emojis**: Always prefix step titles with the corresponding Unicode emoji (e.g. 🐍 Python, 🧪 Tests, 🐳 Docker, 🐙 GitHub, ⚙️ CI/CD, 🧩 WebExtension, 🌐 Frontend/Web, 🔍 Research, 📝 Docs/i18n, 🚀 Deploy/Release, 🛡️ Security, 🧭 Immo-Boussole Domain).
- **Detailed Reference**: See [.agents/rules/step_progress_and_formatting.md](.agents/rules/step_progress_and_formatting.md).
