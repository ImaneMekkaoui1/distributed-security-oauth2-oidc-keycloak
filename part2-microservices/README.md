# Partie 2 — Microservices Spring Boot, Angular et Keycloak

Activité pratique n°5 — Master SDIA, ENSET Mohammedia.

## Objectif et état de validation

Le TP met en place un catalogue et des commandes protégés par Spring Security, ainsi qu’une application Angular qui délègue la connexion à Keycloak. Les compilations, le test HTTP automatisé et la recette Chrome avec Keycloak 26.8.2 ont abouti. La recette Chrome a utilisé une instance jetable avec deux comptes fictifs nommés `user1` et `user2`. Une seconde recette a utilisé le véritable serveur Keycloak de la machine, la realm de travail `enset-realm` et ses comptes existants `user1` et `user2`. Le client `ecom-ui` a été créé puis vérifié par l’API d’administration. Les deux comptes ont terminé la recette dans Chromium visible avec Playwright.

### Références

- Les vidéos du Pr. Mohamed Youssfi sont celles de l’énoncé. Leur contenu intégral était inaccessible pendant l’audit. [Partie 1](https://www.youtube.com/watch?v=GkdfhMiok3c), [partie 2a](https://www.youtube.com/watch?v=33B_nQgQaSs), [partie 2b](https://www.youtube.com/watch?v=YQRYMKbfJTA).
- La documentation du projet de référence présente également deux microservices, des routes Angular, des rôles de realm et un appel Inventory depuis Order. Le projet local utilise un client Angular public avec PKCE et exige l’audience `ecom-api`. [Projet de référence](https://github.com/Hafssa-MI/S-curit-des-syst-mes-distribu-s---Oauth2-OIDC-Keycloak).
- Angular 19.1 accepte Node 22 et TypeScript 5.7. Spring Cloud 2025.0 s’associe à Spring Boot 3.5.x. [Angular](https://angular.dev/reference/versions), [Spring Cloud](https://spring.io/projects/spring-cloud/).

## Architecture

```mermaid
flowchart LR
  U[Utilisateur] --> A[Angular 4200]
  A <-->|OIDC - Authorization Code + PKCE| K[Keycloak 8080 / enset-realm]
  A -->|Bearer JWT| I[Inventory 8087]
  A -->|Bearer JWT| O[Order 8088]
  O -->|OpenFeign + même Access Token| I
  I --> H1[(H2 products-db)]
  O --> H2[(H2 orders-db)]
  K -.->|Clés publiques JWKS| I
  K -.->|Clés publiques JWKS| O
```

- Java cible 21 ; Spring Boot 3.5.8 et Spring Cloud 2025.0.0 (OpenFeign).
- Angular 19.1, TypeScript 5.7, keycloak-js 26.2.5. Angular 19 est conservé pour ce TP local ; utiliser Node 22 (et non Node 24 avec cette version).
- Keycloak 26.8.2 est installé localement et a servi pour la partie 1. L’énoncé demande Keycloak 19.
- Pas de serveur Eureka ni de Config Server : les ports sont fixes, comme dans le projet de référence qui désactive ces composants.
- Les bases H2 sont en mémoire ; les données de démonstration sont recréées à chaque démarrage. La console H2 n'est pas exposée.

## 1. Configuration dans la realm existante

Démarrer Keycloak comme dans la partie 1 :

```bash
cd ~/Downloads/keycloak-26.8.2
bin/kc.sh start-dev --http-host=127.0.0.1 --hostname=http://127.0.0.1:8080
```

Ouvrir http://127.0.0.1:8080/admin/ et sélectionner `enset-realm`.

Vérifier que `USER` et `ADMIN` sont des **realm roles** (majuscules). Dans Users > Role mapping, attribuer `USER` et `ADMIN` à `user1`, seulement `USER` à `user2` (créer `user2` si absent). Ne pas utiliser de mot de passe temporaire pour ces tests locaux. Utiliser des mots de passe de test non publiés.

Dans Clients > Create client, créer `ecom-ui` de type OpenID Connect :

| Paramètre | Valeur |
|---|---|
| Client ID | ecom-ui |
| Client authentication | Off (client public) |
| Standard flow | On |
| Direct access grants | Off |
| Implicit flow | Off |
| Require PKCE | On, S256 |
| Root URL / Home URL | http://localhost:4200/ |
| Valid redirect URIs | http://localhost:4200/* |
| Valid post logout redirect URIs | http://localhost:4200/* |
| Web origins | http://localhost:4200 |

Le client `ecom-ui` a été créé dans la realm de travail `enset-realm`, à côté de `app-test`. La lecture de sa configuration par l’API d’administration a confirmé le client public, le Standard Flow, PKCE S256, les URL et le mapper d’audience. Le modèle `ecom-postman` reste disponible pour les essais facultatifs par mot de passe.

### Ajouter l'audience des API

Les backends exigent la présence de `ecom-api` dans le claim `aud`. Pour ce TP, les deux services partagent cette audience logique.

1. Ouvrir Clients > ecom-ui > Client scopes > ecom-ui-dedicated.
2. Dans Mappers, choisir Add mapper > By configuration > Audience.
3. Name : `ecom-api-audience`. Included Custom Audience : `ecom-api`.
4. Add to access token : On. Add to ID token : Off. Enregistrer.
5. Déconnecter puis reconnecter l'utilisateur afin d'obtenir un nouveau JWT. Le claim `iss` doit être exactement `http://127.0.0.1:8080/realms/enset-realm` et `aud` doit inclure `ecom-api`.

Pour les tests Postman de la partie 2, créer de préférence un autre client local `ecom-postman` : public, Direct access grants activé seulement pour le TP, Standard flow désactivé, même mapper d'audience et rôles realm disponibles. Ne pas utiliser le password grant dans Angular. Une autre possibilité est de tester avec les tokens du client `ecom-ui` issus du flux Authorization Code + PKCE. Le token de la partie 1 sans cette audience doit être rejeté par les API.

### Importer les clients avec kcadm.sh

Les [modèles ecom-ui](config/ecom-ui.json) et [ecom-postman](config/ecom-postman.json) contiennent les paramètres publics et le mapper. Ils s’ajoutent à une realm existante. Depuis la racine du dépôt, avec Keycloak démarré, authentifie-toi dans ton terminal. La commande demande le mot de passe de manière interactive.

```bash
KC="$HOME/Downloads/keycloak-26.8.2/bin/kcadm.sh"
"$KC" config credentials --server http://127.0.0.1:8080 --realm master --user TON_ADMIN
"$KC" get clients -r enset-realm -q clientId=ecom-ui --fields clientId
"$KC" get clients -r enset-realm -q clientId=ecom-postman --fields clientId
```

Pour chaque résultat vide, crée le client correspondant. Si un client existe, compare ses paramètres dans la console. Le client Postman est facultatif et réservé au test local par mot de passe.

```bash
"$KC" create clients -r enset-realm -f part2-microservices/config/ecom-ui.json
"$KC" create clients -r enset-realm -f part2-microservices/config/ecom-postman.json
```

## 2. Lancer les microservices

À partir de la racine de ton dépôt, ouvrir un terminal par processus. Le code cible Java 21 ; utiliser un JDK compatible (Java 21 recommandé si des difficultés Maven apparaissent). Vérifier `java -version` et `mvn -version`.

Terminal 1 (Inventory) :

```bash
cd part2-microservices/backend/inventory-service
mvn clean test
mvn spring-boot:run
```

Terminal 2 (Order), depuis la racine du dépôt :

```bash
cd part2-microservices/backend/order-service
mvn clean test
mvn spring-boot:run
```

Ports : Inventory 8087, Order 8088. Garder les terminaux ouverts. Les tests unitaires inclus vérifient la conversion des rôles sans avoir besoin d'un Keycloak actif. Ils ne remplacent pas les tests HTTP suivants.

## 3. Lancer Angular

Angular 19 exige une version Node compatible, par exemple Node 22. Si nvm est déjà installé :

```bash
nvm install 22
nvm use 22
```

Sinon sur macOS avec Homebrew : `brew install node@22`, puis `export PATH="$(brew --prefix node@22)/bin:$PATH"`.

Depuis la racine du dépôt, dans un troisième terminal :

```bash
node -v
cd part2-microservices/frontend/ecom-app
npm ci
npm run build
npm start
```

Le fichier `package-lock.json` fixe les versions installées par `npm ci`. Aucun Angular CLI global n'est requis. Ouvrir http://localhost:4200/ (utiliser exactement localhost pour respecter l'origine CORS et les redirections).

## 4. Résultats vérifiés et recette Keycloak

| Vérification | Résultat observé |
|---|---|
| Maven, Inventory Service | Compilation Java cible 21 et 2 tests réussis |
| Maven, Order Service | Compilation Java cible 21 et 2 tests réussis |
| Angular sous Node 22.23.5 | `npm install` et `npm run build` réussis, Angular 19.1.8 et TypeScript 5.7.3 |
| Vérification sur les ports du TP | Angular 4200 répond 200, Inventory 8087 et Order 8088 répondent 401 sans jeton |
| Keycloak installé sur le port 8080 | Discovery OIDC 200, issuer conforme et version 26.8.2 vérifiée au démarrage |
| Configuration réelle de `ecom-ui` | PKCE S256, Standard Flow, redirections, origine et mapper `ecom-api` vérifiés via l’API d’administration |
| JWT expiré, mauvaise audience, mauvais issuer, signature invalide, JWT malformé | 401 sur les deux services |
| OPTIONS depuis `http://localhost:4200` | 200 sur les deux services, origine autorisée renvoyée |
| OPTIONS depuis `http://localhost:4300` | 403 sur les deux services |
| Appel OpenFeign pour O01 | Les deux profils reçoivent le produit « Écran » et un total de 2 900 MAD |
| Playwright dans Chromium visible, realm locale | Connexion PKCE S256, accès par rôle, pages Angular, détail OpenFeign et déconnexion vérifiés pour les deux comptes existants |
| JWT de la realm locale | `iss` et rôles conformes, `ecom-api` présent dans l’Access Token et absent de l’ID Token. Signature altérée rejetée avec 401 sur les deux API |
| Renouvellement dans Angular, instance isolée | Requête `refresh_token` observée avec HTTP 200 avant le chargement de O01 |
| Mauvaise audience, instance isolée | 401 sur les deux services avec un JWT Keycloak émis sans audience `ecom-api` |

Le test d’intégration démarre les deux JAR sur des ports locaux éphémères et génère une clé RSA de test en mémoire. Il sert sa clé publique à Spring via JWKS. Les requêtes passent par les filtres de sécurité, les contrôles de rôles, les bases H2 et le client OpenFeign utilisés par l’application.

Les statuts ci-dessous ont été reproduits sur les ports 8087 et 8088 avec les Access Tokens obtenus par Authorization Code + PKCE lors de la connexion des comptes existants à la realm de travail.

| Requête HTTP | Sans jeton | `user2` (USER) | `user1` (USER et ADMIN) |
|---|---|---|---|
| GET /api/products | 401 | 403 | 200 |
| GET /api/products/P01 | — | 200 | 200 |
| GET /api/orders | 401 | 200 | 200 |
| GET /api/orders/O01 | — | 200 | 200 |

Rejouer depuis la racine du dépôt avec Java 21 ou le Java 25 vérifié, Maven et Node 22.

```bash
mvn -f part2-microservices/backend/inventory-service/pom.xml clean package
mvn -f part2-microservices/backend/order-service/pom.xml clean package
node part2-microservices/tests/api-integration.mjs
```

Pour la recette avec les utilisateurs de la realm, importe la [collection Postman](postman/activite-5.postman_collection.json). Renseigne le mot de passe dans le coffre Postman sous `ecom-password` et choisis `username` dans les variables de collection. Après l’authentification, place les valeurs retournées dans le coffre sous `ecom-access-token` et `ecom-refresh-token`. Rejoue le dossier de chaque profil et le renouvellement. Pour l’audience incorrecte, utilise le jeton d’un client de test dépourvu du mapper, par exemple `app-test` si le jeton contient seulement `account`. Pour l’expiration, attends le dépassement de `exp` et de la tolérance d’horloge de Spring Security (60 secondes par défaut).

Dans Angular, connecte `user1` et vérifie Produits, Clients, Commandes et le détail de O01. Après déconnexion, connecte `user2` et ouvre directement `/products` pour vérifier la page Accès refusé. Clients et Commandes doivent rester accessibles. Dans l’onglet Réseau, vérifie le flux code avec `code_challenge_method=S256`, puis déclenche un appel API à moins de 30 secondes de l’expiration pour constater la requête de renouvellement. Garde les valeurs des jetons et des codes hors des captures.

### Diagnostic rapide

- 401 : vérifier signature, expiration, issuer (127.0.0.1 et non localhost) et audience `ecom-api`.
- 403 : vérifier le rôle dans `realm_access.roles`, puis demander un nouveau token.
- CORS : Angular doit être ouvert sur http://localhost:4200 et les API sur 127.0.0.1 ; vérifier `lab.frontend-origin`.
- Erreur sur le détail d’une commande. Vérifier qu’Inventory est démarré et accepte le JWT propagé.
- Formulaire « Mettre à jour le compte » à la première connexion. Renseigner le prénom, le nom et l’adresse de test demandés par la politique de profil de Keycloak.
- Échec de compilation : conserver le message complet Maven/npm avant de modifier les dépendances.

## 5. Captures d’exécution

### Realm de travail

Captures Playwright dans Chromium visible avec Keycloak 26.8.2 et les comptes existants.

| Capture | Observation |
|---|---|
| [![01 · Client ecom-ui](screenshots/local-01-ecom-ui.png)](screenshots/local-01-ecom-ui.png) | Client public, Standard Flow actif, flux direct et implicite désactivés |
| [![02 · Mapper d’audience](screenshots/local-02-audience.png)](screenshots/local-02-audience.png) | Audience `ecom-api` ajoutée à l’Access Token uniquement |
| [![03 · Connexion Keycloak](screenshots/local-03-connexion.png)](screenshots/local-03-connexion.png) | Formulaire de la realm de travail |
| [![04 · Catalogue](screenshots/local-04-catalogue.png)](screenshots/local-04-catalogue.png) | Produits accessibles au compte `user1` |
| [![05 · Clients](screenshots/local-05-clients.png)](screenshots/local-05-clients.png) | Route de démonstration protégée |
| [![06 · Commandes](screenshots/local-06-commandes.png)](screenshots/local-06-commandes.png) | La liste contient notamment O01 |
| [![07 · Détail OpenFeign](screenshots/local-07-detail-openfeign.png)](screenshots/local-07-detail-openfeign.png) | « Écran » provient d’Inventory, total 2 900 MAD |
| [![08 · Déconnexion](screenshots/local-08-deconnexion.png)](screenshots/local-08-deconnexion.png) | Retour à l’accueil avec le bouton Connexion |
| [![09 · Accès refusé](screenshots/local-09-user2-acces-refuse.png)](screenshots/local-09-user2-acces-refuse.png) | Le rôle USER seul ne donne pas accès à la route Produits |
| [![10 · Détail pour user2](screenshots/local-10-user2-detail.png)](screenshots/local-10-user2-detail.png) | Le compte USER conserve l’accès à O01 et au nom du produit |

### Première recette sur l’instance jetable

Les comptes de ces captures étaient fictifs. [Connexion](screenshots/08-angular-login.png) · [Catalogue](screenshots/09-angular-products.png) · [Clients](screenshots/09b-angular-customers.png) · [Commandes](screenshots/10-angular-orders.png) · [Détail](screenshots/11-angular-order-details.png) · [Accès refusé](screenshots/12-angular-user-restrictions.png) · [Déconnexion](screenshots/13-angular-logout.png).

Les réponses HTTP de la recette ont été mesurées directement sur les deux API. La collection Postman reste disponible pour les rejouer. Les captures des terminaux de démarrage et de Postman peuvent compléter le dossier.

## 6. Présenter l’architecture

1. **OpenID Connect** ajoute l’identité à OAuth 2.0. Keycloak authentifie la personne et fournit un ID Token à Angular. **OAuth 2.0** fournit l’Access Token que l’application présente aux API.
2. **Authorization Code + PKCE S256** lie le code de connexion au navigateur qui l’a demandé. Angular envoie une empreinte SHA-256 d’une valeur aléatoire, puis présente la valeur d’origine lors de l’échange du code. Le client public Angular fonctionne sans secret embarqué.
3. **JWT** transporte les claims signés. Les Resource Servers obtiennent les clés publiques par JWKS et valident la signature, l’expiration, l’émetteur et l’audience. Le Refresh Token sert au renouvellement auprès de Keycloak.
4. **RBAC** associe `USER` et `ADMIN` aux opérations métier. Le garde et la navigation d’Angular reflètent ces règles. Spring Security les applique sur chaque requête API.
5. **OpenFeign** transmet l’Access Token courant à Inventory, qui applique ses propres contrôles et fournit le nom du produit à Order. Le prix unitaire vient de la ligne de commande conservée dans H2.

| Classe ou fichier | Rôle |
|---|---|
| `SecurityConfig` (dans chaque service) | Chaîne de sécurité sans session HTTP, CORS pour l’origine Angular et activation de `@PreAuthorize` |
| `RealmRoleConverter` (dans chaque service) | Convertit les rôles de `realm_access.roles` en autorités Spring |
| `ProductController`, `ProductRepository`, `InventorySeed` | Exposent et chargent les produits de démonstration |
| `OrderController`, `OrderRepository`, `OrderSeed` | Exposent les commandes H2 et assemblent les DTO de détail |
| `InventoryClient`, `InventoryFeignConfig` | Déclarent l’appel produit et ajoutent le JWT courant à cet appel |
| `main.ts`, `auth.ts`, `app.ts` | Initialisent Keycloak avant le routeur, gardent les routes, renouvellent le JWT et affichent les pages |

L’audit npm du 3 décembre 2026 signale 54 entrées, dont 17 de sévérité haute et 3 critiques dans l’outillage de build. Le registre propose une montée de version majeure pour les paquets Angular concernés. La version Angular 19.1 demandée reste celle de ce TP local.

La page Clients sert de démonstration de navigation réservée à `USER`. Les commandes de démonstration sont partagées entre comptes disposant de ce rôle. L’environnement du TP utilise HTTP sur la boucle locale.

## 7. Conformité à l’énoncé

| Exigence | État |
|---|---|
| Télécharger et démarrer Keycloak 19 | Partie 1 réalisée avec **Keycloak 26.8.2**, écart de version |
| Créer l’administrateur, la realm et le client | Étapes documentées avec captures dans la partie 1 |
| Créer les utilisateurs et rôles, puis affecter les rôles | Captures pour `user1` et les rôles dans la partie 1. Les vrais JWT de la recette locale ont confirmé `USER` et `ADMIN` pour `user1`, et `USER` sans `ADMIN` pour `user2` |
| Password Grant dans Postman | Succès capturé dans la partie 1 |
| Analyser Access Token et Refresh Token | Capture pour l’Access Token et illustration pour le Refresh Token |
| Renouveler le jeton, tester Client ID et Client Secret, ajuster les paramètres | Étapes déclarées réalisées dans la partie 1, illustrées. Les résultats d’exécution correspondants restent à étayer |
| Sécuriser Spring Boot et Angular avec Keycloak | Builds, tests HTTP et recette Chromium réussis avec les comptes existants de la realm de travail |

Voir le [compte rendu de la partie 1](../part1-keycloak/README.md).
