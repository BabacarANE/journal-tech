---
title: "Sessions, JWT, OAuth 2 : qui êtes-vous et qu'avez-vous le droit de faire ?"
date: 2026-12-11
track: cybersecurite
topic: authentification-sessions-jwt-oauth2
level: intermédiaire
reading: 10
summary: Cookie de session ou JWT ? Et où se place OAuth 2 avec OpenID Connect ? On démêle les trois, on code les deux premiers en Node.js en vérifiant ce qu'il faut vérifier, puis on voit le flux recommandé en 2026 (code d'autorisation avec PKCE).
---

## Pourquoi c'est important

HTTP est un protocole **sans état** : chaque requête arrive seule, sans mémoire de la précédente. Une fois que l'utilisateur a saisi son mot de passe, il faut donc un moyen de le reconnaître aux requêtes suivantes. C'est le rôle de la **session** au sens large, et c'est là que beaucoup d'applications se trompent.

L'OWASP Top 10:2025 consacre une catégorie entière au sujet : **A07, Authentication Failures** (défaillances d'authentification). On y trouve aussi bien les mots de passe faibles que les sessions qui ne sont jamais invalidées ou les jetons mal vérifiés.

En entretien d'alternance, la question « sessions ou JWT ? » revient très souvent. Une bonne réponse montre que vous savez distinguer trois notions qu'on mélange volontiers :

- **Authentification** : prouver qui l'on est (« je suis Alice »).
- **Autorisation** : décider de ce qu'on a le droit de faire (« Alice peut lire ses commandes »).
- **Délégation** : permettre à une application d'agir pour vous sans connaître votre mot de passe. C'est le métier d'OAuth 2.

## Comment ça marche

### 1. La session côté serveur

Après la connexion, le serveur crée une fiche (la session) dans un stockage à lui : mémoire, Redis, base de données. Il envoie au navigateur un **identifiant de session**, une longue valeur aléatoire, dans un **cookie**. Le navigateur renvoie ce cookie automatiquement à chaque requête.

```text
Navigateur                         Serveur
  POST /login  (login, mot de passe) ->  vérifie, crée la session S1 { userId: 42 }
  <- Set-Cookie: sid=S1; HttpOnly; Secure; SameSite=Lax
  GET /moi   Cookie: sid=S1        ->  cherche S1 dans le stockage -> userId 42
  POST /logout                     ->  supprime S1 : le cookie ne vaut plus rien
```

Le cookie ne contient **rien** d'intéressant, juste une clé. Toute l'information reste côté serveur, ce qui rend la déconnexion immédiate.

### 2. Le JWT

Un **JWT** (*JSON Web Token*, RFC 7519, mai 2015) est un jeton **autoportant** : il transporte lui-même ses informations, appelées **claims** (affirmations). Sa forme signée comporte trois parties encodées en base64url, séparées par des points :

```text
en-tête . charge utile . signature
{"alg":"ES256"} . {"sub":"u42","aud":"api-commandes","exp":1796967858} . <signature>
```

Les claims standard à connaître :

| Claim | Signification |
|---|---|
| `iss` | Émetteur du jeton |
| `sub` | Sujet, en général l'identifiant de l'utilisateur |
| `aud` | Destinataire visé (l'API qui doit l'accepter) |
| `exp` / `nbf` | Pas accepté après / avant cette date |
| `iat` | Date d'émission |
| `jti` | Identifiant unique du jeton, utile contre le rejeu |

Le serveur n'a pas besoin de stockage pour vérifier un JWT : il contrôle la signature et les claims. C'est pratique quand plusieurs services doivent valider le même jeton. Le revers : un JWT valide le reste **jusqu'à son expiration**, même après une déconnexion, sauf à ajouter une liste de révocation (ce qui réintroduit un stockage).

Point capital : un JWT **signé n'est pas chiffré**. N'importe qui peut lire la charge utile. La signature garantit seulement qu'elle n'a pas été modifiée.

### 3. OAuth 2 et OpenID Connect

**OAuth 2.0** (RFC 6749, octobre 2012) n'est pas un format de jeton, c'est un **protocole de délégation**. Quatre rôles :

| Rôle | Exemple |
|---|---|
| Propriétaire de la ressource | L'utilisateur |
| Client | Votre application React ou votre backend |
| Serveur d'autorisation | Le fournisseur d'identité (Keycloak, Google, Entra ID…) |
| Serveur de ressources | Votre API |

Le serveur d'autorisation délivre un **access token** (jeton d'accès, souvent un JWT) que le client présente à l'API. OAuth 2 dit « ce client peut faire ceci » ; il ne dit pas officiellement **qui** est l'utilisateur.

**OpenID Connect** (OIDC, spécification Core 1.0, dernier errata de décembre 2023) ajoute cette couche d'identité. Il fournit un **ID token**, toujours un JWT, avec au minimum `iss`, `sub`, `aud`, `exp` et `iat`. Les boutons « Se connecter avec… » reposent très souvent sur OIDC.

Le flux recommandé aujourd'hui est le **code d'autorisation avec PKCE** (*Proof Key for Code Exchange*, RFC 7636, septembre 2015) :

```text
1. Le client tire un secret aléatoire (code_verifier) et en calcule l'empreinte SHA-256 (code_challenge)
2. Il redirige l'utilisateur vers le serveur d'autorisation avec code_challenge et un state aléatoire
3. L'utilisateur s'authentifie chez le serveur d'autorisation (jamais chez le client)
4. Retour vers l'URL de redirection enregistrée avec un code à usage unique
5. Le client échange code + code_verifier contre les jetons
   -> le serveur vérifie que l'empreinte correspond : un code intercepté ne sert à rien seul
6. Le client appelle l'API avec  Authorization: Bearer <access token>
```

La **RFC 9700** (janvier 2025), qui rassemble les bonnes pratiques de sécurité d'OAuth 2.0, rend PKCE obligatoire pour les clients publics (application mobile ou monopage, incapables de garder un secret), le recommande pour les autres, et n'admet que la méthode `S256`. Elle déconseille le flux implicite (jeton renvoyé directement dans l'URL) et interdit le flux « mot de passe » où le client recueille lui-même les identifiants. **OAuth 2.1**, qui intègre ces règles, est encore un brouillon de l'IETF (version 17, fin octobre 2026), pas une RFC.

## Mise en place pas à pas

Démo testée avec **Node.js 22.23.5**, **Express 5.3.0**, **express-session 1.19.0** et **jose 6.3.1** (bibliothèque JWT sans dépendance).

```bash
mkdir demo-auth && cd demo-auth
npm init -y
npm install express@5.3.0 express-session@1.19.0 jose@6.3.1
```

Créez `serveur.mjs`. Le faux annuaire sert uniquement à la démo ; le stockage correct des mots de passe fera l'objet de la leçon sur le hachage.

```javascript
import express from "express";
import session from "express-session";
import { SignJWT, jwtVerify, generateKeyPair } from "jose";

const app = express();
app.use(express.json());
const enProd = process.env.NODE_ENV === "production";

function verifierIdentifiants(login, motDePasse) {
  return login === "alice" && motDePasse === "demo" ? { id: "u42", login } : null;
}

// ---------- 1. Session côté serveur ----------
app.use("/session", session({
  name: enProd ? "__Host-sid" : "sid", // le préfixe __Host- exige HTTPS
  secret: process.env.SESSION_SECRET ?? "a-changer-en-dev",
  resave: false,
  saveUninitialized: false,
  cookie: { httpOnly: true, secure: enProd, sameSite: "lax", maxAge: 30 * 60 * 1000 },
}));

app.post("/session/login", (req, res, next) => {
  const user = verifierIdentifiants(req.body.login, req.body.motDePasse);
  if (!user) return res.status(401).json({ erreur: "identifiants invalides" });
  // Nouvel identifiant après connexion : protège de la fixation de session
  req.session.regenerate((err) => {
    if (err) return next(err);
    req.session.userId = user.id;
    res.json({ ok: true });
  });
});

app.get("/session/moi", (req, res) => {
  if (!req.session.userId) return res.status(401).json({ erreur: "non connecté" });
  res.json({ userId: req.session.userId });
});

app.post("/session/logout", (req, res, next) => {
  req.session.destroy((err) => {
    if (err) return next(err);
    res.clearCookie(enProd ? "__Host-sid" : "sid");
    res.sendStatus(204);
  });
});

// ---------- 2. Jeton JWT signé ----------
const EMETTEUR = "http://localhost:3000";
const AUDIENCE = "api-commandes";
const { publicKey, privateKey } = await generateKeyPair("ES256");

app.post("/jwt/token", async (req, res) => {
  const user = verifierIdentifiants(req.body.login, req.body.motDePasse);
  if (!user) return res.status(401).json({ erreur: "identifiants invalides" });
  const jeton = await new SignJWT({ scope: "commandes:lire" })
    .setProtectedHeader({ alg: "ES256" })
    .setIssuer(EMETTEUR).setAudience(AUDIENCE).setSubject(user.id)
    .setIssuedAt().setExpirationTime("10m")
    .sign(privateKey);
  res.json({ access_token: jeton, token_type: "Bearer", expires_in: 600 });
});

app.get("/jwt/commandes", async (req, res) => {
  const [type, jeton] = (req.headers.authorization ?? "").split(" ");
  if (type !== "Bearer" || !jeton) return res.status(401).json({ erreur: "jeton manquant" });
  try {
    const { payload } = await jwtVerify(jeton, publicKey, {
      algorithms: ["ES256"], // liste fermée : refuse "none" et les confusions d'algorithme
      issuer: EMETTEUR,
      audience: AUDIENCE,
    });
    if (!String(payload.scope).split(" ").includes("commandes:lire")) {
      return res.status(403).json({ erreur: "scope insuffisant" });
    }
    res.json({ pour: payload.sub, commandes: ["C-001", "C-002"] });
  } catch (e) {
    res.status(401).json({ erreur: "jeton invalide", code: e.code });
  }
});

app.listen(3000, () => console.log("http://localhost:3000"));
```

`ES256` est une signature **asymétrique** : la clé privée signe, la clé publique vérifie. Une API qui ne fait que vérifier n'a donc jamais besoin du secret de signature. La paire est régénérée à chaque démarrage, ce qui invalide les anciens jetons ; en production, les clés sont stables et publiées par le serveur d'autorisation.

### Tester avec curl

Lancez `node serveur.mjs`, puis dans un autre terminal :

```bash
# Session : connexion, lecture, déconnexion, puis rejeu de l'ancien cookie
curl -s -c jar.txt -H "Content-Type: application/json" \
  -d '{"login":"alice","motDePasse":"demo"}' localhost:3000/session/login
curl -s -b jar.txt localhost:3000/session/moi            # {"userId":"u42"}
curl -s -b jar.txt -X POST localhost:3000/session/logout
curl -s -b jar.txt localhost:3000/session/moi            # {"erreur":"non connecté"}

# JWT : obtenir un jeton, appeler l'API, lire la charge utile
T=$(curl -s -H "Content-Type: application/json" \
  -d '{"login":"alice","motDePasse":"demo"}' localhost:3000/jwt/token \
  | node -pe 'JSON.parse(require("fs").readFileSync(0)).access_token')
curl -s -H "Authorization: Bearer $T" localhost:3000/jwt/commandes
echo "$T" | cut -d. -f2 | node -pe 'Buffer.from(require("fs").readFileSync(0,"utf8").trim(),"base64url").toString()'
```

Le dernier appel affiche la charge utile en clair, sans aucune clé : preuve qu'un JWT n'est pas un coffre-fort. Si vous modifiez un caractère de cette partie, `jwtVerify` répond `ERR_JWS_SIGNATURE_VERIFICATION_FAILED`. Un jeton dont l'en-tête annonce `"alg":"none"` est rejeté avec `ERR_JOSE_ALG_NOT_ALLOWED`, grâce à la liste `algorithms`.

À noter : le stockage par défaut d'express-session (`MemoryStore`) n'est pas fait pour la production, sa documentation le dit explicitement. Utilisez un stockage partagé comme Redis.

### Côté Spring

Dans votre stack Java, une API qui reçoit des access tokens d'un fournisseur OIDC se configure en **resource server** (modules `spring-security-oauth2-resource-server` et `spring-security-oauth2-jose`). D'après la documentation de Spring Security 7.2.0 :

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://idp.example.com/realms/demo
          audiences: api-commandes
```

Avec `issuer-uri`, Spring découvre les clés publiques du fournisseur et vérifie la signature, `exp`, `nbf` et `iss`. Le contrôle de `aud` n'est **pas** fait par défaut : c'est la propriété `audiences` qui l'active. Chaque scope du jeton devient une autorité préfixée par `SCOPE_` (`SCOPE_commandes:lire`), à utiliser dans vos règles d'accès.

## Bonnes pratiques et pièges courants

- **Ne pas réinventer l'authentification.** Pour une application sérieuse, déléguez à un fournisseur OIDC ou au module de votre framework (Spring Security, `django.contrib.auth`, Laravel Sanctum).
- **Cookie de session bien réglé** : `HttpOnly` (illisible en JavaScript), `Secure` (HTTPS seulement), `SameSite` explicite, pas d'attribut `Domain`, et idéalement le préfixe `__Host-`, que l'OWASP recommande pour les identifiants de session.
- **Régénérer l'identifiant** à la connexion et à chaque changement de privilège, sinon un attaquant qui a imposé un identifiant connu en hérite (fixation de session).
- **Invalider côté serveur à la déconnexion.** Effacer le cookie ne suffit pas : une copie volée resterait valide. Prévoir aussi une expiration par inactivité et une durée maximale.
- **Pas de jeton dans `localStorage`.** L'OWASP le déconseille fortement : une seule faille XSS (leçon du 4 décembre) permet de le lire. Pour une application monopage, le modèle **BFF** (*Backend for Frontend*) garde les jetons côté serveur et ne donne au navigateur qu'un cookie de session.
- **Vérifier un JWT entièrement** : liste fermée d'algorithmes, signature, `exp`, `iss` et **`aud`**. Sans contrôle de l'audience, un jeton émis pour une autre API du même fournisseur passerait.
- **Ne pas faire confiance aux clés annoncées dans l'en-tête** du jeton (`jwk`, `jku`, `x5u`…) : les clés de vérification viennent de votre configuration.
- **Jetons courts, droits minimaux** : quelques minutes de validité pour un access token, des scopes limités, et la rotation des refresh tokens (jetons de renouvellement) pour les clients publics.
- **OAuth : URL de redirection en correspondance exacte** et paramètre `state` vérifié, conformément à la RFC 9700.
- **Session et cookie ≠ protégé contre le CSRF.** Un cookie part automatiquement ; `SameSite` aide, mais l'OWASP rappelle qu'il ne remplace pas un jeton anti-CSRF.

## En entretien

- **« Sessions ou JWT ? »** « Pour une application web classique avec un seul backend, je préfère une session serveur dans un cookie `HttpOnly` : la révocation est immédiate. Le JWT est utile quand plusieurs services doivent vérifier l'identité sans stockage commun, avec une durée de vie courte. »
- **« Quelle différence entre OAuth 2 et OpenID Connect ? »** « OAuth 2 délègue un accès à une API via un access token. OpenID Connect ajoute l'authentification avec l'ID token, qui dit qui est l'utilisateur. »
- **« Que vérifiez-vous sur un JWT ? »** « La signature avec un algorithme imposé, puis l'expiration, l'émetteur et l'audience, et enfin les scopes pour l'autorisation. Et je n'y mets rien de confidentiel, car il est lisible par tous. »

## Mini-exercice (15 minutes)

1. Montez la démo et rejouez tous les appels curl.
2. Retirez `audience` des options de `jwtVerify`, puis signez un jeton avec `setAudience("autre-api")` : constatez qu'il est accepté. Remettez le contrôle et vérifiez le refus (`ERR_JWT_CLAIM_VALIDATION_FAILED`).
3. Ajoutez à la démo une page HTML qui appelle `/session/login` avec `fetch`, connectez-vous depuis le navigateur, puis tapez `document.cookie` dans la console : `sid` n'apparaît pas, grâce à `HttpOnly`. Vérifiez ses attributs dans les outils de développement (onglet Application ou Stockage).
4. Ajoutez une route `/jwt/logout` qui enregistre le `jti` du jeton dans un `Set` et faites rejeter ces jetons par `/jwt/commandes`. Notez ce que vous venez de réintroduire : un stockage côté serveur.

## Sources

- OWASP Top 10:2025, A07 Authentication Failures : https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/
- OWASP, Session Management Cheat Sheet : https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP, JSON Web Token Cheat Sheet : https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html
- RFC 7519, JSON Web Token : https://www.rfc-editor.org/rfc/rfc7519
- RFC 8725, JWT Best Current Practices : https://www.rfc-editor.org/info/rfc8725
- RFC 6749, OAuth 2.0 : https://www.rfc-editor.org/rfc/rfc6749
- RFC 7636, PKCE : https://www.rfc-editor.org/info/rfc7636
- RFC 9700, Best Current Practice for OAuth 2.0 Security : https://www.rfc-editor.org/rfc/rfc9700.html
- IETF, brouillon OAuth 2.1 : https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- OpenID Connect Core 1.0 : https://openid.net/specs/openid-connect-core-1_0.html
- Spring Security, OAuth 2.0 Resource Server JWT : https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html
- express-session, documentation : https://github.com/expressjs/session
- jose, documentation : https://github.com/panva/jose
