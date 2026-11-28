# Partie 1 — Gestion des identités avec Keycloak

![Keycloak](https://img.shields.io/badge/Keycloak-26.8.2-4D4D4D) ![OAuth](https://img.shields.io/badge/OAuth-2.0-2563EB) ![OIDC](https://img.shields.io/badge/OpenID%20Connect-OIDC-2563EB) ![Postman](https://img.shields.io/badge/Postman-API%20Testing-FF6C37)

[Retour au projet](../README.md) · [Partie 2 — Microservices sécurisés](../part2-microservices/README.md)

## Objectifs

Mettre en place un serveur d'identité centralisé, administrer les utilisateurs et leurs habilitations, puis étudier l'émission et le renouvellement des jetons OAuth 2.0 au moyen de Postman. Cette configuration constitue le socle de la seconde partie.

## 1. Environnement

| Composant | Configuration |
|---|---|
| Serveur d'identité | Keycloak 26.8.2 |
| Runtime | Java 25 · macOS |
| Realm | `enset-realm` |
| Client initial | `app-test` (OpenID Connect) |
| Rôles de realm | `USER`, `ADMIN` |
| Utilisateur du test initial | `user1` |
| Serveur local | `http://127.0.0.1:8080` |

L'environnement utilise Keycloak 26.8.2 ; l'énoncé prescrit la version 19. Les étapes peuvent donc différer dans l'interface.

```bash
cd ~/Downloads/keycloak-26.8.2
bin/kc.sh start-dev --http-host=127.0.0.1
```

Le mode développement est réservé à un usage local. L'interface d'administration est disponible à l'adresse http://127.0.0.1:8080/admin/.

![Synthèse du démarrage](illustrations/00-keycloak-startup.svg)

*Figure 1 — Illustration pédagogique du démarrage, issue du journal synthétisé.*

## 2. Configuration des identités

### Administration et isolation du domaine

Le compte administrateur permet de gérer les ressources de Keycloak. La realm `enset-realm` constitue un domaine d'identité distinct de la realm d'administration `master`.

| Création de l'administrateur | Connexion à la console |
|---|---|
| ![Création du compte](screenshots/01-admin-creation.png) | ![Console de connexion](screenshots/02-admin-login.png) |

![Création de la realm](screenshots/03-realm-creation.png)

*Figure 2 — Initialisation du domaine applicatif.*

### Client OpenID Connect

Dans **Clients → Create client**, créer `app-test`. Pour le test initial par mot de passe, configurer un client public avec `Client authentication` désactivé et `Direct access grants` activé.

![Client OIDC](screenshots/04-client-creation.png)

*Figure 3 — Enregistrement du client applicatif.*

### Utilisateurs et rôles

Les habilitations sont définies au niveau de la realm, puis affectées aux comptes via **Users → Role mapping**.

| Compte | Rôles applicatifs |
|---|---|
| `user1` | `USER`, `ADMIN` |
| `user2` | `USER` (profil confirmé lors de la partie 2) |

![Rôles de realm](screenshots/05-realm-roles.png)

| Création du compte de test | Affectation des habilitations |
|---|---|
| ![Utilisateur](screenshots/06-user-creation.png) | ![Role mapping](screenshots/07-role-mapping.png) |

## 3. Authentification OAuth 2.0 avec Postman

```mermaid
sequenceDiagram
    participant P as Postman
    participant K as Keycloak
    P->>K: POST /token (password grant)
    K->>K: Validation du client et des identifiants
    K-->>P: Access Token + Refresh Token
    P->>K: POST /token (refresh_token)
    K-->>P: Nouveau jeton d'accès
```

**Endpoint commun**

```http
POST http://127.0.0.1:8080/realms/enset-realm/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
```

### Collection et modèles reproductibles

Importer la [collection Postman v2.1](postman/oauth2-keycloak.postman_collection.json). Le coffre Postman fournit `part1-password`, `part1-refresh-token` et `part1-client-secret`. Après le Password Grant, placer le jeton de renouvellement dans le coffre pour exécuter le second test. En cas de rotation, remplacer la valeur par le nouveau jeton. Les scripts vérifient la réponse sans écrire les jetons dans les variables de collection.

Les modèles [realm](config/enset-realm-realm.json), [client public](config/app-test.json) et [client de service](config/app-service.json) servent à créer des ressources absentes. Les utilisateurs et leurs mots de passe sont configurés localement. Keycloak génère le secret du client de service.

```bash
KC="$HOME/Downloads/keycloak-26.8.2/bin/kcadm.sh"
"$KC" config credentials --server http://127.0.0.1:8080 --realm master --user TON_ADMIN
# Seulement si la realm est absente
"$KC" create realms -f part1-keycloak/config/enset-realm-realm.json
# Seulement pour les clients absents
"$KC" create clients -r enset-realm -f part1-keycloak/config/app-test.json
"$KC" create clients -r enset-realm -f part1-keycloak/config/app-service.json
```

### Password Grant

| Paramètre | Valeur |
|---|---|
| `grant_type` | `password` |
| `client_id` | `app-test` |
| `username` | `user1` |
| `password` | Valeur locale, non publiée |

Le premier essai a échoué car les accès directs étaient désactivés. L'activation de **Direct access grants** a permis d'obtenir une réponse HTTP 200.

<details>
<summary>Diagnostic de l'erreur initiale</summary>

![Erreur unauthorized_client](screenshots/08-postman-error.png)

![État initial du client](screenshots/09-client-settings-before.png)

</details>

![Authentification réussie](screenshots/10-password-authentication.png)

*Figure 4 — Réponse HTTP 200 après correction de la configuration.*

![Structure de la réponse](illustrations/12-token-response.svg)

*Figure 5 — Représentation expurgée de la réponse OAuth 2.0.*

Le flux par mot de passe est étudié uniquement pour satisfaire l'exercice historique. L'application Angular utilise Authorization Code avec PKCE, et non ce flux.

## 4. Analyse des JWT

Un JWT compact comprend trois segments : header, payload et signature. Décoder son contenu permet de lire les claims ; vérifier la signature, l'émetteur, l'audience et les échéances est nécessaire avant de l'accepter.

| Propriété observée | Access Token | Refresh Token |
|---|---|---|
| Algorithme (`alg`) | RS256 | HS512 |
| Type (`typ`, payload) | Bearer | Refresh |
| Client (`azp`) | `app-test` | `app-test` |
| Durée initiale (`exp - iat`) | 300 s | 1 800 s |
| Destination | Ressources protégées | Serveur d'autorisation |

Le claim `iss` identifie la realm. Dans le jeton d'accès initial, `aud` vaut `account` et `realm_access.roles` inclut `USER` et `ADMIN`. Les valeurs de session et les jetons complets sont volontairement omis.

![Décodage du jeton d'accès](screenshots/11-access-token-decoded.png)

*Figure 6 — Inspection des claims de l'Access Token.*

![Structure du Refresh Token](illustrations/13-refresh-token-claims.svg)

*Figure 7 — Synthèse des claims du Refresh Token fourni.*

## 5. Renouvellement du jeton d'accès

Sur le même endpoint, utiliser les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| `grant_type` | `refresh_token` |
| `client_id` | `app-test` |
| `refresh_token` | Jeton de renouvellement valide, conservé localement |
| `client_secret` | Uniquement si le client est confidentiel |

Une réponse réussie fournit un nouvel Access Token et, suivant la configuration, un Refresh Token renouvelé. Le jeton de renouvellement ne doit jamais être présenté aux API métier.

![Flux de renouvellement](illustrations/14-refresh-grant.svg)

*Figure 8 — Schéma du renouvellement OAuth 2.0.*

## 6. Authentification du client

Pour étudier `client_credentials`, utiliser le client confidentiel `app-service` avec **Client authentication** et **Service accounts roles** activés. Les paramètres sont `grant_type=client_credentials`, `client_id` et `client_secret`. Le jeton représente le compte de service, non un utilisateur humain.

À distinguer du Password Grant d'un client confidentiel, qui utilise les identifiants de l'utilisateur **et** l'authentification du client.

![Flux Client Credentials](illustrations/15-client-credentials.svg)

*Figure 9 — Principe d'authentification d'un compte de service.*

## 7. Gestion de la durée de vie des jetons

Dans **Realm settings → Tokens**, modifier `Access Token Lifespan`. Les paramètres `SSO Session Idle` et `SSO Session Max`, ainsi que les limites propres au client, influencent la validité des sessions et du renouvellement. Comparer les champs `expires_in` et `refresh_expires_in` après émission de nouveaux jetons.

![Paramètres des jetons](illustrations/16-token-settings.svg)

*Figure 10 — Paramètres de validité à contrôler.*

## 8. Synthèse de validation

| Exercice | Élément disponible |
|---|---|
| Démarrage | Journal synthétisé |
| Administration, realm, client, rôles et utilisateur | Captures d'exécution |
| Password Grant | Capture HTTP 200 |
| Analyse Access Token | Capture de décodage |
| Analyse Refresh Token | Synthèse des claims communiqués |
| Refresh Grant | Manipulation déclarée réalisée ; schéma |
| Client ID / Client Secret | Manipulation déclarée réalisée ; schéma, flux exact non établi |
| Modification des durées | Manipulation déclarée réalisée ; valeurs finales non conservées |

Les PNG de `screenshots/` constituent les captures disponibles ; les SVG de `illustrations/` sont des synthèses ou des schémas explicatifs. Les trois dernières manipulations restent à étayer par des captures réelles. La collection respecte le schéma Postman v2.1. Sur une instance Keycloak 26.8.2 isolée, des requêtes HTTP fondées sur les modèles ont obtenu 200 pour Password Grant, Refresh Grant et Client Credentials avec des identifiants temporaires. Cette nouvelle vérification complète les preuves historiques.

## Ressources

[Vidéo du TP — Partie 1](https://www.youtube.com/watch?v=GkdfhMiok3c) · [Documentation Keycloak](https://www.keycloak.org/documentation)
