# 🚀 Hands-on Lab : Agentic IA Testing - Human in the Loop
**Durée :** 45 minutes | **Cible :** `https://www.saucedemo.com/`

Bienvenue dans cet atelier pratique ! Aujourd'hui, vous n'allez pas simplement écrire des tests : vous allez **entraîner et superviser un Agent IA** pour concevoir une stratégie, rédiger un plan de tests, automatiser avec Playwright et chasser des bugs.

> **Règle d'or (Human-in-the-Loop) :** L'IA est votre copilote ultra-rapide, mais **vous êtes le commandant de bord**. Relisez, challengez et validez chaque livrable généré avant de passer à l'étape suivante.

---

## 🛠️ Pré-requis (2 min)
* URL de l'application : `https://www.saucedemo.com/`
* Comptes de test disponibles sur l'application :
  * `standard_user` / `secret_sauce` (Parcours nominal)
  * `locked_out_user` / `secret_sauce` (Utilisateur bloqué)
  * `problem_user` / `secret_sauce` (Utilisateur avec anomalies UI/fonctionnelles)
  * `performance_glitch_user` / `secret_sauce` (Utilisateur avec latence réseau)

---

## 🧠 Étape 1 : Créer le Skill "Stratégie de Tests" (8 min)

Un **Skill** est un ensemble d'instructions expertes que vous donnez à votre IA pour standardiser sa façon de réfléchir.

### Action 1.1 : Définir le Skill et générer la stratégie
Copiez ce prompt dans votre assistant IA (Cursor, VS Code Copilot / MCP, Claude, etc.). *Astuce : Si votre IDE supporte les fichiers de règles (ex: `.cursorrules` ou `.github/copilot-instructions.md`), vous pouvez y sauvegarder la partie "Rôle & Règles".*

```text
[SKILL : ARCHITECTE STRATÉGIE DE TESTS]
Tu es un Lead QA Architect expert en stratégie de test agile et analyse des risques.
Ta mission est de produire une stratégie de tests concise et actionnable.

Règles du Skill :
1. Identifier le périmètre fonctionnel (In-Scope / Out-of-Scope).
2. Analyser les risques métier et techniques (Matrice Impact / Probabilité).
3. Définir la pyramide des tests et les types de tests requis (Fonctionnel, UI, Sécurité basique, Performance).
4. Identifier les jeux de données et personas critiques.
5. Définir les critères d'entrée et de sortie (Definition of Done).

[TÂCHE]
Applique ce Skill pour générer la stratégie de tests de l'application e-commerce : https://www.saucedemo.com/ 
Prends en compte les différents profils utilisateurs disponibles sur la page d'accueil (standard_user, locked_out_user, problem_user, performance_glitch_user).
Sauvegarde le résultat dans un fichier nommé `docs/strategie-tests.md`.
```

### ✋ Checkpoint Human-in-the-Loop :
* L'IA a-t-elle bien identifié les risques liés à la gestion du panier et du tunnel de paiement (Checkout) ?
* A-t-elle prévu des tests spécifiques pour `problem_user` et `performance_glitch_user` ? Si non, demandez-lui d'ajuster !

---

## 📋 Étape 2 : Créer le Skill "Plan de Tests" (8 min)

Maintenant que la stratégie est validée, nous allons créer un second Skill pour transformer ces risques en scénarios de tests structurés.

### Action 2.1 : Générer le Plan de Tests
Exécutez le prompt suivant :

```text
[SKILL : INGÉNIEUR CONCEPTION DE PLAN DE TESTS]
Tu es un Senior QA Engineer spécialisé dans la conception de cas de tests exhaustifs (nominaux, alternatifs et cas limites / edge cases).

Règles du Skill :
1. Structurer chaque cas de test avec : ID, Titre, Priorité (P1/P2/P3), Préconditions, Étapes détaillées, Données de test et Résultat attendu.
2. Couvrir systématiquement : le chemin heureux (Happy Path), les erreurs de saisie (Negative Testing), et la persistance/réinitialisation des données.
3. Utiliser un format Markdown clair (tableaux ou structure Gherkin).

[TÂCHE]
En te basant sur `docs/strategie-tests.md`, génère le Plan de Tests complet pour https://www.saucedemo.com/ couvrant :
- L'authentification (tous les profils)
- Le catalogue produits (tri, navigation)
- La gestion du panier (ajout, suppression, persistance)
- Le tunnel de commande (Checkout - validation des champs)
- Le menu latéral (Reset App State, Logout)

Sauvegarde le résultat dans `docs/plan-de-tests.md`.
```

### ✋ Checkpoint Human-in-the-Loop :
* Regardez la section **Checkout** et **Panier** dans `docs/plan-de-tests.md`. L'IA a-t-elle pensé à tester un checkout avec un panier vide ? Ou des caractères spéciaux dans le formulaire ? Si non, exigez qu'elle les ajoute !

---

## 🤖 Étape 3 : Automatisation avec Playwright & Agent/MCP (12 min)

Passons à l'exécution ! Nous allons demander à l'Agent d'écrire les tests automatisés en respectant les bonnes pratiques Playwright.

### Action 3.1 : Générer la suite de tests Playwright
*(Si vous utilisez **Playwright MCP**, l'agent va ouvrir le navigateur en direct pour inspecter les éléments avant d'écrire le code !)*

```text
[TÂCHE : AUTOMATISATION PLAYWRIGHT]
Tu es un expert en automatisation Playwright avec TypeScript.
En utilisant le navigateur (via MCP si disponible) et en t'appuyant sur `docs/plan-de-tests.md`, crée un fichier de test `tests/saucedemo.spec.ts`.

Exigences techniques strictes :
1. Utilise uniquement des sélecteurs résilients et accessibles (`getByRole`, `getByPlaceholder`, `getByTestId`). Interdiction d'utiliser des sélecteurs CSS fragiles (ex: `.btn_primary`).
2. Structure le code avec `test.describe()` et `test.beforeEach()`.
3. Implémente les scénarios P1 suivants :
   - Connexion réussie avec `standard_user` (vérifier le titre "Products").
   - Échec de connexion avec `locked_out_user` (vérifier le message d'erreur exact sans attendre de redirection).
   - Parcours complet : ajout d'un produit au panier, vérification du badge panier, et passage de commande complet.
   - Validation des erreurs du formulaire Checkout lorsque les champs sont vides.
4. Ajoute des assertions explicites (`expect`) à chaque étape clé.
```

### Action 3.2 : Lancer et vérifier les tests
Exécutez la commande suivante dans votre terminal :
```bash
npx playwright test --ui
```
*(Ou `npx playwright test` pour une exécution headless).*

### ✋ Checkpoint Human-in-the-Loop :
* Si un test échoue, analysez la trace Playwright : est-ce un bug de votre sélecteur IA ou un vrai comportement de l'application ? Corrigez avec l'aide de l'IA.

---

## 🏆 Étape 4 : Le Défi "Bug Hunt" (10 min)

**Mission :** Sauce Demo est truffé de bugs fonctionnels et de validation volontairement (ou involontairement) présents ! Votre objectif est d'en **trouver un maximum en 10 minutes** et de les documenter de manière professionnelle.

### Comment procéder ?
1. **Combinez vos forces :** Utilisez votre agent IA (demandez-lui de générer des tests exploratoires agressifs ou d'utiliser MCP pour tester des cas tordus) **ET** explorez manuellement l'application en tant que `standard_user` ou `problem_user`.
2. **Pistes d'investigation :**
   * Comportement du panier (panier vide, rafraîchissement de page...).
   * Validation des champs du formulaire Checkout (formats invalides).
   * Fonctionnalités du menu latéral (`Reset App State`).
   * Comportement spécifique de `problem_user` (images, boutons, tris).
3. **Documentez vos découvertes avec l'IA :** Utilisez le prompt ci-dessous pour générer votre rapport de bugs officiel dans `docs/rapport-bugs.md` :

```text
[SKILL : RAPPORTEUR D'ANOMALIES QA]
Je viens de découvrir un comportement anormal sur Sauce Demo : [DÉCRIVEZ ICI CE QUE VOUS AVEZ VU].
Rédige une fiche de bug standardisée dans `docs/rapport-bugs.md` contenant :
- Bug ID (BUG-01, BUG-02...)
- Titre clair et concis
- Sévérité (Critique / Majeure / Mineure) & Priorité (P1 / P2 / P3)
- Environnement & Profil utilisateur utilisé
- Étapes pour reproduire (numérotées)
- Résultat attendu
- Résultat constaté
```

⏱️ **À la fin des 10 minutes, soyez prêts à partager le nombre de bugs trouvés et votre bug le plus critique !**