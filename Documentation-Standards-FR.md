# 📐 Standards de Documentation & Contribution IA Immo-Boussole

Ce document établit les standards officiels de rédaction, d'organisation, de traduction et de maintenance de la documentation pour l'ensemble des dépôts et du wiki central de l'organisation **Immo-Boussole**.

---

## 🎯 Principes Fondamentaux

1. **L'Anglais comme Source de Vérité** : Toutes les fonctionnalités, spécifications et guides doivent être rédigés en anglais en priorité (`README.md`, `<Sujet>-EN.md`).
2. **Parité Bilingue en Français** : Toute documentation utilisateur et publique doit disposer d'un équivalent français rigoureux (`README.fr.md`, `<Sujet>-FR.md`) maintenu à jour dans la même tâche ou pull request.
3. **Spécifications Internes Développeur** : Les documents d'architecture technique (`.ai/`), les règles d'agents IA (`.agents/rules/`) et les commentaires de code restent rédigés en anglais.
4. **Priorité au Contenu Textuel** : Privilégier un texte clair, exhaustif, des tableaux markdown et des diagrammes mermaid. Éviter d'exiger des captures d'écran manuelles pour les premières passes documentaires.
5. **Espace de Noms de l'Organisation** : Toujours utiliser `https://github.com/Immo-Boussole/<repo>` dans l'ensemble des liens, badges et exemples de code.

---

## 📁 Matrice Documentaire des Dépôts

| Dépôt | Documentation Utilisateur | Spécifications Développeur | Règles Agents IA |
|---|---|---|---|
| **immo-boussole** | `README.md`, `README.fr.md`, `TRANSLATING.md` | `.ai/ADR.md`, `.ai/CONTEXT.md`, `.ai/DESIGN.md`, `.ai/ROADMAP.md`, `.ai/TECH_STACK.md`, `.ai/TESTING.md` | `AGENTS.md`, `.agents/rules/` |
| **immo-boussole-extension** | `README.md`, `README.fr.md`, `TRANSLATING.md`, `PRIVACY.md`, `PRIVACY.fr.md`, `TERMS.md`, `TERMS.fr.md`, `docs/STORE_PUBLISHING_SETUP.md` | Docstrings du code, types TypeScript | `AGENTS.md`, `.agents/rules/` |
| **immo-boussole-orchestrator** | `README.md`, `README.fr.md`, `IMPLEMENTATION_PLAN.md` | Docstrings du code, typage Python | `AGENTS.md`, `.agents/rules/` |
| **immo-boussole.wiki** | Wiki Central (`*-EN.md`, `*-FR.md`, `Home.md`, `_Sidebar.md`) | — | `AGENTS.md`, `.agents/rules/` |

---

## 🧭 Bannière de Navigation Standard Multi-Dépôts

Chaque `README.md` et `README.fr.md` doit comporter ce bandeau de navigation directement sous le titre principal et les badges :

```markdown
> 🧭 **Organisation Immo-Boussole** : [Application Web](https://github.com/Immo-Boussole/immo-boussole) • [Extension Web](https://github.com/Immo-Boussole/immo-boussole-extension) • [Orchestrateur](https://github.com/Immo-Boussole/immo-boussole-orchestrator) • [Wiki Central](https://github.com/Immo-Boussole/immo-boussole/wiki)
```

---

## 📑 Structure du Wiki & Conventions de Pages

1. **Nommage Apparié** :
   - Anglais : `<Nom-Du-Sujet>-EN.md`
   - Français : `<Nom-Du-Sujet>-FR.md`
2. **Syntaxe des Liens Wiki** :
   - Anglais : `[Titre du lien](<Nom-Du-Sujet>-EN)`
   - Français : `[Titre du lien](<Nom-Du-Sujet>-FR)`
3. **Mise à Jour de la Navigation** :
   - Dès qu'un nouveau guide est ajouté, mettre à jour `Home.md` et `_Sidebar.md` avec les liens sous les sections linguistiques correspondantes.

---

## 🤖 Processus de Documentation pour les Agents IA

Lors de l'ajout d'une fonctionnalité ou d'une modification architecturale :
1. Identifier tous les dépôts et documents impactés.
2. Mettre à jour la documentation en anglais (`README.md`, guides wiki, docs `.ai/`).
3. Traduire et synchroniser les contreparties en français (`README.fr.md`, guides wiki `-FR`).
4. Vérifier l'intégrité des liens et commiter les modifications avec des messages en Conventional Commits (anglais).
