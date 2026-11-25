# Partie 1 — Keycloak, OAuth 2.0 et OpenID Connect

Activité 5 — Sécurité des systèmes distribués | Master SDIA, ENSET Mohammedia.

## Objectif et environnement

Configurer Keycloak et valider les mécanismes d'authentification et d'autorisation avec Postman avant de sécuriser une architecture Spring Boot / Angular.

- Keycloak 26.8.2, Java 25, macOS ; version 19 demandée dans l'énoncé, version 26.8.2 utilisée pour ce TP. L'acceptation de cette différence par l'enseignant reste à confirmer.
- Realm : `enset-realm` ; client OpenID Connect : `app-test` ; utilisateur de test : `user1` ; rôles : `USER`, `ADMIN`.
- URL locale : `http://127.0.0.1:8080`.

**Traçabilité :** les images du dossier `screenshots/` sont des captures réelles fournies dans le document Word ou la conversation, avec occultation des données sensibles. Le dossier `illustrations/` contient des synthèses de données fournies ou des schémas pédagogiques explicitement identifiés, et non des captures d'exécution. Les derniers tests sont déclarés réalisés ; leurs résultats exacts ne sont pas visibles dans le document Word.

## 1. Télécharger et démarrer Keycloak

Après téléchargement et décompression de Keycloak 26.8.2 :

```bash
cd ~/Downloads/keycloak-26.8.2
bin/kc.sh start-dev --http-host=127.0.0.1
```

Le journal fourni confirme le démarrage sur le port 8080. Ce mode est réservé au développement local.

![Synthèse du journal de démarrage](illustrations/00-keycloak-startup.svg)

## 2. Créer le compte administrateur

Accéder à `http://127.0.0.1:8080`, créer un compte administrateur, puis se connecter à la console via `/admin/`.

![Création du compte administrateur](screenshots/01-admin-creation.png)

![Connexion administrateur](screenshots/02-admin-login.png)

## 3. Créer la Realm

Dans Manage realms, créer `enset-realm` et l'activer. Une realm isole les utilisateurs, les clients et les rôles.

![Création de la Realm](screenshots/03-realm-creation.png)

## 4. Créer le client

Dans Clients, créer un client OpenID Connect avec le Client ID `app-test`. Pour le premier test Password Grant, utiliser un client public (`Client authentication: OFF`) avec `Direct access grants` activé. Le flux direct par mot de passe est utilisé pour l'exercice uniquement ; en production privilégier Authorization Code avec PKCE.

![Création du client](screenshots/04-client-creation.png)

## 5. Créer les rôles et l'utilisateur

Créer les rôles de realm `USER` et `ADMIN`. Créer `user1`, définir un mot de passe local non temporaire et affecter les deux rôles via Role mapping.

![Rôles de Realm](screenshots/05-realm-roles.png)

![Création de user1](screenshots/06-user-creation.png)

![Affectation des rôles](screenshots/07-role-mapping.png)

## 6. Authentification avec Postman

Endpoint commun aux tests :

```http
POST http://127.0.0.1:8080/realms/enset-realm/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
```

| Paramètre | Valeur |
|---|---|
| grant_type | password |
| client_id | app-test |
| username | user1 |
| password | Mot de passe local (non publié) |

Le premier essai a retourné `400 Bad Request` / `unauthorized_client` car Direct access grants n'était pas activé. La configuration ci-dessous montre l'état avant correction. Après activation de cette option et sauvegarde, le test a retourné `200 OK`.

![Erreur initiale Postman](screenshots/08-postman-error.png)

![Configuration avant correction](screenshots/09-client-settings-before.png)

![Authentification réussie](screenshots/10-password-authentication.png)

![Réponse JSON expurgée](illustrations/12-token-response.svg)

## 7. Analyser les deux JWT

Un JWT comporte un en-tête, un payload et une signature. Le décodage permet d'inspecter les claims mais ne garantit pas l'authenticité du token.

| Champ | Access Token | Refresh Token |
|---|---|---|
| Algorithme indiqué | RS256 | HS512 |
| Type du payload | Bearer | Refresh |
| Client (azp) | app-test | app-test |
| Durée observée (exp - iat) | 300 s | 1800 s |
| Usage | Appel de ressources protégées | Obtention d'un nouvel Access Token |

Dans l'Access Token, `realm_access.roles` contient notamment `ADMIN` et `USER`. Le claim `iss` désigne la realm ; `aud` vaut `account` dans cet Access Token. Le Refresh Token est réservé au serveur d'autorisation, pas aux API métier.

![Décodage réel de l'Access Token](screenshots/11-access-token-decoded.png)

![Claims du Refresh Token fourni](illustrations/13-refresh-token-claims.svg)

## 8. Tester le renouvellement avec Refresh Token

Dans Postman, réutiliser l'endpoint commun et envoyer `grant_type=refresh_token`, `client_id=app-test` et le Refresh Token local. Si l'authentification client est activée, fournir également le Client Secret. Un succès retourne un nouvel Access Token, et selon la configuration un Refresh Token renouvelé.

![Schéma du test Refresh Token](illustrations/14-refresh-grant.svg)

Test déclaré réalisé ; capture du résultat non fournie.

## 9. Tester Client ID et Client Secret

Pour le flux `client_credentials`, activer Client authentication et Service account roles sur un client confidentiel. Récupérer le secret dans Credentials sans le publier. Envoyer `grant_type=client_credentials`, `client_id=app-test` et `client_secret` dans Postman. Le token obtenu représente le compte de service et non `user1`. Si l'on teste plutôt le Password Grant avec un client confidentiel, conserver `grant_type=password` et ajouter le secret aux paramètres du test précédent.

![Schéma du test client](illustrations/15-client-credentials.svg)

Test avec Client ID et Client Secret déclaré réalisé ; flux exact et capture du résultat non fournis.

## 10. Modifier les paramètres des tokens

Dans Realm settings > Tokens, ajuster Access Token Lifespan. Pour la validité des sessions et des Refresh Tokens, vérifier aussi les paramètres de session (notamment SSO Session Idle et SSO Session Max, ainsi que les éventuelles limites propres au client). Relancer le test et comparer `expires_in` et `refresh_expires_in`.

![Paramètres de durée](illustrations/16-token-settings.svg)

Les durées observées dans la réponse fournie sont 300 et 1800 secondes. Les nouvelles valeurs après modification n'ont pas été communiquées ; la modification est déclarée réalisée.

## Bilan

La première partie a permis de configurer Keycloak, les identités et les rôles, puis de tester les mécanismes OAuth 2.0. Les résultats d'authentification par mot de passe et de décodage JWT sont documentés par des captures réelles. Les autres tests sont déclarés terminés et accompagnés d'illustrations, à compléter par les captures réelles si exigées par l'enseignant.

## Sécurité et reproductibilité

Ne jamais publier les mots de passe, les JWT complets, les Client Secrets, les identifiants de session ni la base Keycloak. Révoquer les sessions et renouveler les identifiants exposés. Les exports de realm et de collection Postman ne sont pas inclus : ils doivent être réalisés depuis l'environnement local puis vérifiés avant publication. Le dossier `screenshots/` ne contient que des images expurgées.

## Vidéo de référence

- [Keycloak — partie 1](https://www.youtube.com/watch?v=GkdfhMiok3c) (lien de l'énoncé).
