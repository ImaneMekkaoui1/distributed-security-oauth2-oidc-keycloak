# Partie 2 — Architecture microservices sécurisée

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.8-6DB33F) ![Angular](https://img.shields.io/badge/Angular-19.1-DD0031) ![Keycloak](https://img.shields.io/badge/Keycloak-26.8.2-4D4D4D) ![OpenFeign](https://img.shields.io/badge/Spring%20Cloud-OpenFeign-6DB33F)

[Retour au projet](../README.md) · [Partie 1 — Keycloak](../part1-keycloak/README.md)

## Présentation

L'application e-commerce associe deux microservices REST, une interface Angular et un fournisseur d'identité Keycloak. L'autorisation est appliquée côté serveur selon les rôles de realm ; les appels interservices propagent le JWT courant.

## 1. Architecture et technologies

```mermaid
flowchart LR
    U[Utilisateur] --> A[Angular :4200]
    A <-->|Code + PKCE S256| K[Keycloak :8080]
    A -->|Bearer JWT| I[Inventory :8087]
    A -->|Bearer JWT| O[Order :8088]
    O -->|OpenFeign + JWT| I
    I --> H1[(H2 products-db)]
    O --> H2[(H2 orders-db)]
    K -.->|JWKS| I
    K -.->|JWKS| O
```

| Composant | Version / responsabilité |
|---|---|
| Java | Cible 21 ; compilation vérifiée avec Temurin 25 |
| Spring Boot / Spring Cloud | 3.5.8 / 2025.0.0 |
| Angular / TypeScript | 19.1 / 5.7 |
| Node.js | 22 |
| Keycloak / keycloak-js | 26.8.2 / 26.2.5 |
| H2 | Bases en mémoire distinctes |

Les ports sont fixes ; aucun serveur Eureka ou Config Server n'est nécessaire.

| Composant | Adresse |
|---|---|
| Keycloak | http://127.0.0.1:8080 |
| Inventory | http://127.0.0.1:8087 |
| Order | http://127.0.0.1:8088 |
| Angular | http://localhost:4200 |

## 2. Configuration Keycloak

Conserver la realm `enset-realm` et le client `app-test`. Créer ou vérifier les comptes `user1` (USER + ADMIN) et `user2` (USER). Les mots de passe de test sont saisis localement.

```bash
~/Downloads/keycloak-26.8.2/bin/kc.sh start-dev --http-host=127.0.0.1 --hostname=http://127.0.0.1:8080
```

### Client Angular `ecom-ui`

| Paramètre | Valeur |
|---|---|
| Client authentication | OFF (public) |
| Standard flow | ON |
| Direct access grants / Implicit flow | OFF |
| PKCE | S256 |
| Root URL / Home URL | `http://localhost:4200/` |
| Redirect et post-logout redirect URIs | `http://localhost:4200/*` |
| Web origins | `http://localhost:4200` |
| Issuer | `http://127.0.0.1:8080/realms/enset-realm` |

![Configuration du client](screenshots/local-01-ecom-ui.png)

### Audience des API

Dans **Clients → ecom-ui → Client scopes → ecom-ui-dedicated → Mappers**, créer un mapper de type Audience nommé `ecom-api-audience`. Définir Included Custom Audience sur `ecom-api`, activer Add to access token et désactiver Add to ID token.

![Mapper d'audience](screenshots/local-02-audience.png)

### Modèles de configuration

Les fichiers [ecom-ui.json](config/ecom-ui.json) et [ecom-postman.json](config/ecom-postman.json) contiennent les paramètres publics nécessaires. Le second client est réservé aux tests locaux par Password Grant.

Depuis la racine du dépôt :

```bash
KC="$HOME/Downloads/keycloak-26.8.2/bin/kcadm.sh"
"$KC" config credentials --server http://127.0.0.1:8080 --realm master --user TON_ADMIN
"$KC" get clients -r enset-realm -q clientId=ecom-ui --fields clientId
"$KC" get clients -r enset-realm -q clientId=ecom-postman --fields clientId
```

Créer uniquement les clients absents, après vérification de la configuration locale :

```bash
"$KC" create clients -r enset-realm -f part2-microservices/config/ecom-ui.json
"$KC" create clients -r enset-realm -f part2-microservices/config/ecom-postman.json
```

## 3. Démarrage

Le superviseur `node scripts/local.mjs start` regroupe les processus dans un terminal après `npm ci` dans le frontend. L’arrêt s’effectue avec `Ctrl+C` ou `node scripts/local.mjs stop` depuis un autre terminal. Le superviseur laisse un Keycloak démarré séparément en fonctionnement. Si `KEYCLOAK_HOME` désigne l’installation de Keycloak et que le port 8080 est libre, il démarre et arrête aussi ce serveur. Ce script utilise les groupes de processus et les sockets Unix sous macOS ou Linux.

Avec Keycloak actif, lancer les services dans des terminaux distincts depuis la racine du dépôt :

```bash
mvn -f part2-microservices/backend/inventory-service/pom.xml spring-boot:run
```

```bash
mvn -f part2-microservices/backend/order-service/pom.xml spring-boot:run
```

```bash
# Utiliser Node 22 (nvm use 22 si nvm est installé)
node -v
cd part2-microservices/frontend/ecom-app
npm ci
npm run build
npm start
```

Ouvrir http://localhost:4200/ exactement (origine CORS et redirection OIDC). Aucun Angular CLI global n'est requis.

## 4. Mécanismes de sécurité

```mermaid
sequenceDiagram
    participant A as Angular
    participant K as Keycloak
    participant O as Order
    participant I as Inventory
    A->>K: Authorization Code + PKCE S256
    K-->>A: Code d’autorisation
    A->>K: Échange du code avec code_verifier
    K-->>A: Jetons OIDC
    A->>O: GET /api/orders/O01 + Bearer JWT
    O->>O: Validation JWT et rôle USER
    O->>I: GET /api/products/P01 + Bearer JWT
    I->>I: Validation JWT et rôle USER
    I-->>O: Informations produit
    O-->>A: Détail enrichi
```

| Élément | Rôle |
|---|---|
| `SecurityConfig` | Chaîne de sécurité stateless, CORS, Resource Server, autorisation par méthode |
| `RealmRoleConverter` | Conversion de `realm_access.roles` en autorités Spring |
| `ProductController`, `ProductRepository`, `InventorySeed` | Catalogue et données de démonstration |
| `OrderController`, `OrderRepository`, `OrderSeed` | Gestion des commandes et assemblage des détails |
| `InventoryClient`, `InventoryFeignConfig` | Appel interservices et propagation du JWT |
| `main.ts`, `auth.ts`, `app.ts` | Initialisation OIDC, renouvellement, routes et affichage |

Les deux API vérifient signature, expiration, issuer et audience `ecom-api`. Angular est un client public : aucun secret n'est embarqué. Les gardes Angular orientent la navigation. L’autorisation des requêtes relève de Spring Security.

## 5. Tests et validation

### Reproduire les tests

Depuis la racine du dépôt :

```bash
mvn -f part2-microservices/backend/inventory-service/pom.xml clean package
mvn -f part2-microservices/backend/order-service/pom.xml clean package
node part2-microservices/tests/api-integration.mjs
```

Le script d’intégration utilise une clé RSA de test et des ports éphémères pour exercer les API et OpenFeign. Il couvre aussi le rôle ADMIN sans USER, l’absence de rôles de realm malgré des rôles de client, les audiences multiples, l’absence d’audience, la date de validité future et les ressources inconnues. La [pipeline CI](../.github/workflows/ci.yml) exécute ces contrôles et le build Angular sous Node.js 22. Pour tester avec la realm réelle, importer la [collection Postman v2.1](postman/activite-5.postman_collection.json). Utiliser le coffre Postman (`ecom-password`, `ecom-access-token`, `ecom-refresh-token`) et le client `ecom-postman` configuré localement.

### Résultats de la recette du 3 décembre 2026

| API | Sans jeton | USER (`user2`) | USER + ADMIN (`user1`) |
|---|---:|---:|---:|
| GET `/api/products` | 401 | 403 | 200 |
| GET `/api/products/P01` | — | 200 | 200 |
| GET `/api/orders` | 401 | 200 | 200 |
| GET `/api/orders/O01` | — | 200 | 200 |

| Contrôle | Résultat documenté |
|---|---|
| Maven | 2 tests réussis par service |
| Angular | Build réussi sous Node 22 |
| JWT invalide, expiré, mauvais issuer ou audience | 401 lors des tests automatisés |
| CORS | Origine Angular autorisée ; origine 4300 refusée |
| Keycloak local | Connexion PKCE S256, rôles, audience et logout confirmés |
| JWT Keycloak local à signature altérée | 401 sur les deux API |
| OpenFeign | O01 affiche « Écran » ; total de 2 900 MAD |
| Renouvellement et mauvaise audience Keycloak | Vérifiés sur l'instance isolée |

Les essais navigateur ont utilisé Chromium et Playwright, d'abord sur une instance isolée, puis sur la realm locale et ses comptes existants. Les valeurs marquées `—` ne sont pas rapportées pour cette matrice.

## 6. Galerie d'exécution

### Authentification

![Connexion Keycloak](screenshots/local-03-connexion.png)

*Connexion à la realm de travail.*

### Parcours ADMIN + USER

| Catalogue | Clients |
|---|---|
| ![Produits](screenshots/local-04-catalogue.png) | ![Clients](screenshots/local-05-clients.png) |

![Commandes](screenshots/local-06-commandes.png)

*Liste des commandes accessibles au profil USER.*

![Détail enrichi](screenshots/local-07-detail-openfeign.png)

*Le nom du produit est obtenu auprès d'Inventory par OpenFeign ; le prix est issu de la ligne de commande.*

### Parcours USER et fin de session

![Accès interdit](screenshots/local-09-user2-acces-refuse.png)

*Le catalogue est réservé au rôle ADMIN.*

![Détail utilisateur](screenshots/local-10-user2-detail.png)

*Le profil USER conserve l'accès au détail de commande.*

![Déconnexion](screenshots/local-08-deconnexion.png)

*Retour à l'accueil après déconnexion.*

<details>
<summary>Captures complémentaires — recette sur instance isolée</summary>

[Connexion](screenshots/08-angular-login.png) · [Catalogue](screenshots/09-angular-products.png) · [Clients](screenshots/09b-angular-customers.png) · [Commandes](screenshots/10-angular-orders.png) · [Détail](screenshots/11-angular-order-details.png) · [Accès refusé](screenshots/12-angular-user-restrictions.png) · [Déconnexion](screenshots/13-angular-logout.png).

</details>

## 7. Diagnostic et limites

| Symptôme | Contrôle recommandé |
|---|---|
| 401 | JWT, signature, expiration, issuer et audience |
| 403 | Rôles de realm et renouvellement du jeton |
| CORS | Origine exacte `http://localhost:4200` et `lab.frontend-origin` |
| Détail indisponible | État d'Inventory et propagation du JWT |

Le TP est local (HTTP, H2 en mémoire, commandes partagées entre profils USER, page Clients de démonstration). Il ne constitue pas une architecture de production. L’audit npm recense 54 entrées, dont 17 de sévérité haute et 3 critiques. Les entrées critiques concernent `piscina`, `tar` et `websocket-driver` dans la chaîne d’outillage. Les remédiations proposées par npm pour ces entrées impliquent une montée majeure d’Angular CLI ou du constructeur. La simulation `npm audit fix --dry-run --json` conserve les 54 entrées et signale des conflits de dépendances homologues. Le verrou reste inchangé. Un correctif dans les plages existantes doit réduire le nombre d’alertes et passer le build sous Node 22 avant adoption. Les mises à jour majeures doivent faire l’objet d’une migration séparée. Keycloak 26.8.2 remplace la version 19 demandée. La correspondance exacte aux vidéos n'a pas été vérifiée intégralement ; la [partie 1](../part1-keycloak/README.md#8-synthèse-de-validation) précise les preuves encore manquantes.

## Références

- Cours de Mohamed Youssfi : [Partie 2a](https://www.youtube.com/watch?v=33B_nQgQaSs) · [Partie 2b](https://www.youtube.com/watch?v=YQRYMKbfJTA)
- [Projet de référence consulté](https://github.com/Hafssa-MI/S-curit-des-syst-mes-distribu-s---Oauth2-OIDC-Keycloak) : comparaison des fonctionnalités et de l'architecture.
- [Compatibilité Angular](https://angular.dev/reference/versions) · [Spring Cloud](https://spring.io/projects/spring-cloud/) · [Keycloak](https://www.keycloak.org/documentation)
