# 🎙️ Guide : Agentic IA Testing - Human in the Loop
**Durée totale :** 45 minutes  
**Cible :** QA Engineers, Développeurs, Tech Leads  
**Application cible :** `https://www.saucedemo.com/`  

---

## 🎯 Objectifs Pédagogiques
À l'issue de ces 45 minutes, les participants sauront :
1. **Structurer la pensée de l'IA** via des *Skills* (instructions système / prompts réutilisables) pour générer une Stratégie et un Plan de tests pertinents.
2. **Collaborer avec un Agent (Human-in-the-loop)** via Playwright & MCP (Model Context Protocol) pour générer des tests automatisés maintenables (sélecteurs accessibles, POM).
3. **Garder l'esprit critique** : l'IA génère vite, mais c'est l'humain qui valide, oriente sur les cas limites (*edge cases*) et qualifie les anomalies.

---

## ⏱️ Chronométrage Détaillé (45 Minutes)

### 00:00 - 05:00 | Introduction & Setup (5 min)
* **Pitch (3 min) :** Pourquoi l'approche *Agentic* change la donne ? Passer du "copier-coller de code" à la supervision d'agents autonomes capables de naviguer, analyser et coder. Insister sur le **Human-in-the-loop** : l'IA propose, l'humain dispose (garde-fous, validation métier).
* **Vérification technique (2 min) :** S'assurer que tout le monde a accès à son IDE (VS Code / Cursor) avec son assistant IA (et idéalement le serveur Playwright MCP actif) ainsi que le Cahier du Participant.

### 05:00 - 13:00 | Étape 1 : Créer le Skill "Stratégie de Tests" (8 min)
* **Action :** Les participants utilisent le Prompt 1 pour définir un *Skill* de Stratégie de Tests et l'appliquent à `saucedemo.com`.
* **Point d'attention Animateur :** Vérifier que l'IA identifie bien les personas spécifiques de Sauce Demo (`standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`) et les risques associés (authentification, panier, tunnel d'achat, gestion d'état).
* **Debrief rapide (1 min) :** Demander à un participant quels risques majeurs son agent a identifiés.

### 13:00 - 21:00 | Étape 2 : Créer le Skill "Plan de Tests" (8 min)
* **Action :** À partir de la stratégie validée par l'humain, les participants utilisent le Prompt 2 pour créer le *Skill* Plan de Tests et générer les scénarios détaillés (Gherkin ou tabulaire).
* **Point d'attention Animateur :** Insister sur le rôle *Human-in-the-loop* : l'IA oublie souvent les tests négatifs profonds (ex: validation des champs du checkout, rafraîchissement de page, reset de l'état). Inviter les participants à exiger de l'IA l'ajout de cas limites.

### 21:00 - 33:00 | Étape 3 : Automatisation avec Playwright & MCP (12 min)
* **Action :** Les participants demandent à l'agent (via MCP ou Chat) de traduire les scénarios critiques en tests Playwright TypeScript.
* **Bonnes pratiques à rappeler en live :**
  * Exiger des sélecteurs résilients (`getByRole`, `getByPlaceholder`, `getByTestId`).
  * Éviter les attentes fixes (`waitForTimeout`).
  * Si un *Page Object Model* (POM) est utilisé, demander à l'IA de respecter l'architecture existante.
* **Exécution :** Lancer `npx playwright test` pour vérifier que les tests passent au vert (ou détectent déjà des comportements étranges !).

### 33:00 - 43:00 | Étape 4 : 🏆 Le Défi "Bug Hunt" (10 min)
* **Consigne :** L'application Sauce Demo contient de vrais bugs fonctionnels et de validation. En combinant l'exploration assistée par IA (MCP / tests exploratoires générés) et leur propre intuition de testeur, les participants doivent **trouver un maximum de bugs** et les **documenter proprement** (avec l'aide de l'IA pour formater le rapport de bug).
* **Indice à donner à la 38ème minute si besoin :** *"Avez-vous testé le tunnel d'achat avec un panier vide ? Ou saisi des chiffres dans le prénom ? Ou utilisé le bouton Reset App State ?"*

### 43:00 - 45:00 | Clôture & Podium (2 min)
* Révéler la liste des bugs cachés (voir `grille_bugs_animateur.md`).
* Féliciter celui/celle qui a trouvé et documenté le plus de bugs pertinents.
* Conclusion : *"L'IA a multiplié notre vitesse d'exécution, mais c'est votre esprit critique qui a trouvé les failles métier."*