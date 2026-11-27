# Distributed Systems Security — OAuth2, OIDC & Keycloak

Activité pratique n°5 du module Sécurité des systèmes distribués, Master SDIA, ENSET Mohammedia. Enseignant Pr. Mohamed Youssfi.

## Objectif

Mettre en œuvre l'authentification et l'autorisation avec Keycloak, OAuth 2.0 et OpenID Connect dans une architecture distribuée.

## Partie 1 — Keycloak et Postman

[Documentation détaillée, captures et illustrations](part1-keycloak/README.md).

Configuration et tests déclarés réalisés avec Keycloak 26.8.2 (version différente de celle de l'énoncé). Certaines étapes ne disposent pas encore de captures réelles.

## Partie 2 — Spring Boot et Angular

Sécurisation d'une architecture microservices avec Keycloak,
Spring Security, OAuth2 et OpenID Connect.

- Inventory Service
- Order Service
- Communication interservices avec OpenFeign
- Propagation des tokens JWT
- Frontend Angular
- Contrôle des accès basé sur les rôles

[Documentation détaillée de la partie 2](part2-microservices/README.md)

Les deux builds Maven, le build Angular et les tests HTTP passent. Chromium et Playwright ont validé la connexion PKCE S256, les autorisations, le détail OpenFeign et la déconnexion avec les deux comptes existants de la realm `enset-realm` sur Keycloak 26.8.2. Les captures et la matrice HTTP figurent dans le compte rendu de la partie 2.

## Sécurité

Les mots de passe, Client Secrets et tokens complets ne doivent jamais être versionnés.
