# 🕵️ Grille de Correction du Défi (Confidentiel Animateur)

Voici la liste de référence des anomalies présentes sur `https://www.saucedemo.com/` (incluant les bugs fonctionnels classiques de l'application et les anomalies liées aux profils spéciaux) pour valider les rapports des participants à la fin des 45 minutes.

## 📋 Liste des Bugs de Référence

| Bug ID | Résumé / Titre | Étapes de reproduction | Résultat Attendu | Résultat Constaté | Sévérité |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **B-1** | **Checkout autorisé avec un panier vide** | 1. Se connecter (`standard_user`).<br>2. Cliquer sur l'icône Panier sans ajouter de produit.<br>3. Cliquer sur le bouton `Checkout`. | L'utilisateur ne doit pas pouvoir continuer et un message d'erreur explicite doit s'afficher (ex: *"Votre panier est vide"*). | L'utilisateur accède directement au formulaire d'informations du Checkout avec un panier vide (ou est bloqué sans aucun message d'explication selon la version). | **Critique (P1)** |
| **B-2** | **Non-persistance du panier après rafraîchissement / reconnexion** | 1. Ajouter un produit au panier.<br>2. Se déconnecter puis se reconnecter (ou vider le sessionStorage / rafraîchir dans certains contextes). | Les articles du panier devraient être conservés pour l'utilisateur connecté. | Le panier est réinitialisé / vidé. | **Majeure (P1)** |
| **B-3** | **Aucune validation sur le champ "First Name" (Prénom)** | 1. Aller au Checkout (Étape 1).<br>2. Saisir uniquement des chiffres (`12345`) ou caractères spéciaux (`@@@`) dans *First Name*.<br>3. Remplir les autres champs et cliquer sur `Continue`. | Un message d'erreur de validation devrait bloquer la saisie (ex: *"First name is invalid"*). | Le formulaire est validé et passe à l'étape suivante sans erreur. | **Majeure (P1)** |
| **B-4** | **Aucune validation sur le champ "Last Name" (Nom)** | 1. Aller au Checkout (Étape 1).<br>2. Saisir des chiffres ou caractères spéciaux (`9999` / `###`) dans *Last Name*.<br>3. Cliquer sur `Continue`. | Un message d'erreur de validation devrait s'afficher. | Le formulaire accepte les caractères invalides et passe à l'étape 2. | **Majeure (P1)** |
| **B-5** | **Aucune validation sur le format du "Zip/Postal Code"** | 1. Aller au Checkout (Étape 1).<br>2. Saisir des lettres (`ABCDE`) ou un seul caractère dans *Zip/Postal Code*.<br>3. Cliquer sur `Continue`. | Un message d'erreur sur le format du code postal devrait s'afficher. | Le code postal alphabétique est accepté sans erreur. | **Majeure (P1)** |
| **B-6** | **"Reset App State" ne réinitialise pas les boutons des produits** | 1. Ajouter plusieurs produits au panier (les boutons passent à `Remove`).<br>2. Ouvrir le menu burger > cliquer sur `Reset App State`.<br>3. Observer la liste des produits. | Le badge du panier disparaît **ET** tous les boutons `Remove` sur la page repassent à `Add to cart`. | Le compteur du panier retombe à 0, mais les boutons sur les fiches produits restent bloqués sur `Remove`. | **Critique (P1)** |

---

## 🌟 Bugs Bonus (Si les participants explorent avec `problem_user`)
Si des participants ont eu le réflexe d'utiliser le compte `problem_user` défini dans leur stratégie :
* **B-7 (UI) :** Toutes les images du catalogue affichent le même chien (`sl-404.jpg`).
* **B-8 (Fonctionnel) :** Impossible de supprimer un produit depuis la page catalogue une fois ajouté (le bouton `Remove` ne répond pas).
* **B-9 (Checkout) :** Dans le formulaire Checkout, saisir un texte dans *Last Name* écrase le contenu du champ *First Name*.
* **B-10 (Catalogue) :** Le menu déroulant de tri (*Name Z to A*, *Price low to high*) est totalement inopérant.

---

## 🏆 Critères de victoire pour le Défi
Pour départager les participants à la 43ème minute :
1. **Nombre de bugs valides identifiés** (1 point par bug).
2. **Qualité de la documentation** (1 point bonus si le rapport contient : étapes claires, résultat attendu vs constaté, et sévérité).
3. **Automatisation de la preuve** (2 points bonus si le participant a généré un test Playwright qui échoue en mettant en évidence l'un des bugs, par exemple B-3 ou B-6 !).