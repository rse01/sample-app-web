# 📚 Documentation : Agentic IA Testing - Human in the Loop

Ce document sert de référence méthodologique et technique pour comprendre l'architecture, les concepts et les bonnes pratiques mis en œuvre lors de l'atelier sur `https://www.saucedemo.com/`.

---

## 1. Architecture : Comment fonctionne l'Agentic Testing ?

Contrairement à une utilisation basique d'un LLM (chat textuel), l'approche **Agentic Testing** repose sur une boucle d'interaction entre trois composants :

1. **L'Orchestrateur (LLM + Skills) :** C'est le cerveau. Il reçoit les règles métier (les *Skills*) et décide quelles actions entreprendre pour atteindre l'objectif.
2. **Les Outils (MCP - Model Context Protocol) :** Le serveur Playwright MCP expose des outils (`browser_navigate`, `browser_click`, `browser_fill_form`, `browser_snapshot`) permettant à l'IA d'observer le vrai DOM et d'agir sur le navigateur.
3. **Le Superviseur (Human-in-the-Loop) :** L'ingénieur QA qui valide les livrables intermédiaires, pose les garde-fous techniques et arbitre les résultats.

```text
[Humain (Skills & Garde-fous)] 
       │
       ▼
[Agent IA (Orchestrateur)] ◄──► [Serveur Playwright MCP] ◄──► [Application Web]
       │
       ▼
[Livrables : Stratégie, Plan, Code Playwright, Rapport de Bugs]
```

---

## 2. Le Concept de "Skills" (Compétences IA)

Un **Skill** est un prompt système structuré et réutilisable qui enferme l'IA dans un rôle précis avec des contraintes strictes de format et de qualité.

### Anatomie d'un bon Skill QA :
* **Rôle & Posture :** *"Tu es un Lead QA Architect..."*
* **Règles méthodologiques :** Liste numérotée d'exigences non négociables (ex: matrice de risques, format Gherkin, priorité P1/P2/P3).
* **Contraintes de sortie :** Nom du fichier cible et format attendu (Markdown, TypeScript).

### Les 3 Skills utilisés dans cet atelier :
1. **Skill Stratégie (`[SKILL : ARCHITECTE STRATÉGIE DE TESTS]`) :** Évalue les risques et définit la couverture globale.
2. **Skill Conception (`[SKILL : INGÉNIEUR CONCEPTION DE PLAN DE TESTS]`) :** Décline les risques en cas de tests nominaux et négatifs.
3. **Skill Anomalie (`[SKILL : RAPPORTEUR D'ANOMALIES QA]`) :** Standardise la remontée de bugs (Étapes, Attendu, Constaté, Sévérité).

---

## 3. Les Garde-fous Techniques Playwright

Lorsque l'IA génère du code d'automatisation, elle a tendance à privilégier la rapidité sur la maintenabilité. Le rôle *Human-in-the-Loop* impose ces règles :

### Hiérarchie des sélecteurs (du meilleur au pire)
1. **Accessibilité (Recommandé) :** `page.getByRole('button', { name: 'Login' })`
2. **Placeholders / Labels :** `page.getByPlaceholder('Username')`
3. **Attributs de test dédiés :** `page.getByTestId('error')`
4. **Sélecteurs CSS / XPath (À proscrire) :** `.submit-button`, `//div[2]/button` (cassent au moindre refactoring UI).

### Gestion des assertions et attentes
* **Ne jamais utiliser `page.waitForTimeout(3000)`** : ralentit les tests et crée de l'instabilité (*flakiness*).
* **Privilégier les web-first assertions** : `await expect(locator).toBeVisible()` ou `await expect(locator).toContainText(...)` qui intègrent un mécanisme de *retry* automatique.

---

## 4. Structure recommandée du dépôt (Repository)

Pour pérenniser cette approche dans un projet réel, organisez vos fichiers ainsi :

```text
projet-saucedemo-ia/
├── .github/
│   └── copilot-instructions.md   # Règles globales et Skills permanents
├── .vscode/
│   └── mcp.json                  # Configuration du serveur Playwright MCP
├── docs/
│   ├── strategie-tests.md        # Généré par le Skill 1
│   ├── plan-de-tests.md          # Généré par le Skill 2
│   └── rapport-bugs.md           # Généré lors du Bug Hunt
├── tests/
│   ├── pages/                    # Page Object Models (LoginPage, InventoryPage...)
│   └── saucedemo.spec.ts         # Tests générés et validés par l'humain
└── playwright.config.ts          # Configuration Playwright (traces, screenshots)
```

---

## 5. Checklist de Validation "Human-in-the-Loop"

Avant d'accepter et de fusionner (*merge*) un test généré par un Agent IA, vérifiez toujours ces 5 points :
- [ ] **Pertinence métier :** Le test vérifie-t-il une vraie règle métier et pas seulement qu'une page s'affiche ?
- [ ] **Indépendance :** Le test peut-il tourner seul et dans n'importe quel ordre ?
- [ ] **Lisibilité :** Les noms de tests (`test('...')`) décrivent-ils clairement le comportement attendu ?
- [ ] **Faux positifs :** Le test échoue-t-il vraiment si l'application est cassée ?
- [ ] **Nettoyage :** Le code généré est-il exempt de commentaires superflus ou de code mort ?