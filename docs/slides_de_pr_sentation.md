---
marp: true
theme: default
paginate: true
---

# 🤖 Agentic IA Testing : Human-in-the-Loop
### De la Stratégie de Tests à la Chasse aux Bugs en 45 minutes
**Cible :** `https://www.saucedemo.com/`  
**Stack :** IA Agentique • MCP (Model Context Protocol) • Playwright

---

## 🎯 L'Agenda de l'Atelier (45 min)

* **00 - 05 min :** Introduction & Concept *Human-in-the-Loop*
* **05 - 13 min :** Étape 1 — Créer le Skill **Stratégie de Tests**
* **13 - 21 min :** Étape 2 — Créer le Skill **Plan de Tests**
* **21 - 33 min :** Étape 3 — Automatisation **Playwright & MCP**
* **33 - 43 min :** Étape 4 — 🏆 **Défi "Bug Hunt"**
* **43 - 45 min :** Clôture & Podium

---

## 🧠 Pourquoi "Agentic + Human-in-the-Loop" ?

| Approche Classique (Copilot) | Approche Agentique (MCP) | Rôle de l'Humain (HITL) |
| :--- | :--- | :--- |
| Génère du texte statique | Interagit avec le navigateur | Définit les **Skills** (règles métier) |
| Hallucine des sélecteurs | Inspecte le DOM réel | Valide les **Checkpoints** |
| Copier-coller manuel | Exécute & corrige (*Healer*) | Détecte les **failles logiques** |

> *"L'IA multiplie la vitesse d'exécution, l'humain garantit la pertinence métier."*

---

## 🛠️ Étape 1 : Le Skill "Stratégie de Tests" (8 min)

* **Objectif :** Standardiser la réflexion de l'IA comme un *Lead QA Architect*.
* **À vérifier (Checkpoint Humain) :**
  * Périmètre In-Scope / Out-of-Scope clair ?
  * Risques métier identifiés (Panier, Checkout) ?
  * Prise en compte des personas (`standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`) ?
* **Livrable :** `docs/strategie-tests.md`

---

## 📋 Étape 2 : Le Skill "Plan de Tests" (8 min)

* **Objectif :** Transformer la stratégie en cas de tests actionnables.
* **À vérifier (Checkpoint Humain) :**
  * Présence des parcours nominaux (*Happy Path*) ?
  * Présence des tests négatifs et cas limites (*Edge Cases*) ?
  * Couverture de la persistance des données et du *Reset App State* ?
* **Livrable :** `docs/plan-de-tests.md`

---

## 🎭 Étape 3 : Automatisation Playwright & MCP (12 min)

* **Objectif :** Traduire les scénarios P1 en code exécutable et maintenable.
* **Garde-fous techniques imposés à l'Agent :**
  * ✅ Sélecteurs accessibles : `getByRole`, `getByPlaceholder`, `getByTestId`
  * ❌ Zéro sélecteur CSS fragile (`.btn_primary`) ou `waitForTimeout`
  * ✅ Assertions explicites (`expect`) sur le contenu réel
* **Commande :** `npx playwright test --ui`
* **Livrable :** `tests/saucedemo.spec.ts`

---

## 🏆 Étape 4 : Le Défi "Bug Hunt" (10 min)

**Votre mission :** Trouver et documenter un maximum de bugs sur Sauce Demo !

* **Armes autorisées :** Exploration IA (MCP), tests négatifs agressifs, et votre intuition de testeur.
* **Barème des points :**
  * **1 pt** par bug valide trouvé
  * **+1 pt** si documenté proprement (`docs/rapport-bugs.md`)
  * **+2 pts** si prouvé par un test Playwright automatisé !

⏱️ **Top chrono : 10 minutes !**

---

## 🏁 Clôture : Ce qu'il faut retenir

1. **Les Skills** évitent de réécrire les mêmes consignes et cadrent l'IA.
2. **MCP** connecte l'IA à la réalité du navigateur (fini les sélecteurs inventés).
3. **L'esprit critique** reste irremplaçable : l'IA vérifie que le code fonctionne, l'humain vérifie que le produit a du sens.

**Merci à tous pour votre participation !**