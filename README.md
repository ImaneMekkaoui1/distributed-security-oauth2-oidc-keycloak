# Distributed Systems Security — OAuth 2.0, OIDC & Keycloak

![Java](https://img.shields.io/badge/Java-21-ED8B00) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.8-6DB33F) ![Angular](https://img.shields.io/badge/Angular-19.1-DD0031) ![Keycloak](https://img.shields.io/badge/Keycloak-26.8.2-4D4D4D) ![OAuth 2.0](https://img.shields.io/badge/OAuth-2.0-2563EB)

**Activité pratique n°5 · Sécurité des systèmes distribués**

Master SDIA — ENSET Mohammedia | Pr. Mohamed Youssfi

## Présentation

Ce projet met en œuvre la gestion centralisée des identités et la protection d'une application e-commerce distribuée. Keycloak authentifie les utilisateurs. Spring Security contrôle les accès aux API et Angular fournit l’interface utilisateur. Les microservices communiquent avec OpenFeign en propageant le jeton d'accès.

## Architecture

```mermaid
flowchart LR
    U[Utilisateur] --> UI[Angular :4200]
    UI <-->|Authorization Code + PKCE S256| KC[Keycloak :8080]
    UI -->|JWT| INV[Inventory :8087]
    UI -->|JWT| ORD[Order :8088]
    ORD -->|OpenFeign + JWT| INV
    INV --> DB1[(H2 Products)]
    ORD --> DB2[(H2 Orders)]
    KC -.->|JWKS| INV
    KC -.->|JWKS| ORD
```

## Organisation du dépôt

| Module | Contenu | Documentation |
|---|---|---|
| `part1-keycloak` | Realm, clients, utilisateurs, rôles, tests OAuth 2.0 et analyse JWT | [Partie 1](part1-keycloak/README.md) |
| `part2-microservices` | API Spring Boot, application Angular, configuration OIDC, tests et recette | [Partie 2](part2-microservices/README.md) |

## Aperçu de l'application

![Catalogue des produits](part2-microservices/screenshots/local-04-catalogue.png)

*Catalogue accessible au profil ADMIN authentifié.*

![Détail d'une commande](part2-microservices/screenshots/local-07-detail-openfeign.png)

*Détail enrichi par un appel interservices sécurisé.*

## Démarrage

Prérequis : JDK compatible Java 21, Maven, Node.js 22 et Keycloak 26.8.2. Configurer la realm `enset-realm` et le client `ecom-ui` selon la [documentation](part2-microservices/README.md#2-configuration-keycloak).

Depuis la racine du dépôt, démarrer les applications dans un terminal. Le superviseur utilise un Keycloak déjà actif par défaut. Définir `KEYCLOAK_HOME` uniquement pour lui confier aussi son démarrage.

```bash
npm --prefix part2-microservices/frontend/ecom-app ci
node scripts/local.mjs start
# Depuis un second terminal
node scripts/local.mjs stop
```

L’application est accessible sur [localhost:4200](http://localhost:4200/). Les [commandes par service](part2-microservices/README.md#3-démarrage) restent disponibles.

## Validation

La recette documentée le 3 décembre 2026 comprend quatre tests unitaires Maven réussis, le build Angular, les tests HTTP d'intégration et les parcours navigateur de `user1` et `user2` sur la realm locale.

| API | Sans jeton | USER | USER + ADMIN |
|---|---:|---:|---:|
| Catalogue | 401 | 403 | 200 |
| Commandes | 401 | 200 | 200 |
| Détail O01 | — | 200 | 200 |

La [pipeline CI](.github/workflows/ci.yml) compile les services, exécute les tests Maven et HTTP, puis génère le build Angular.

## Périmètre et sécurité

Le TP utilise Keycloak 26.8.2 à la place de Keycloak 19 indiqué dans l'énoncé. Les services sont destinés à un laboratoire local, non à un déploiement de production. Les limites et le niveau de preuve de chaque test sont précisés dans les documentations des deux parties. Aucun secret ni jeton complet ne doit être versionné.

## Ressources

- Cours : [Keycloak](https://www.youtube.com/watch?v=GkdfhMiok3c) · [Microservices 1](https://www.youtube.com/watch?v=33B_nQgQaSs) · [Microservices 2](https://www.youtube.com/watch?v=YQRYMKbfJTA)
- [Documentation Keycloak](https://www.keycloak.org/documentation) · [Spring Security](https://docs.spring.io/spring-security/reference/) · [Angular](https://angular.dev/)
