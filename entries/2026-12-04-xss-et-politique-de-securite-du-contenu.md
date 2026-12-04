---
title: XSS et politique de sécurité du contenu : empêcher qu'un texte devienne un script
date: 2026-12-04
track: cybersecurite
topic: xss-et-politique-de-securite-du-contenu
level: intermédiaire
reading: 9
summary: Le cross-site scripting reste en tête des faiblesses logicielles. On apprend à afficher des données non fiables selon leur contexte, puis à ajouter un filet de sécurité avec une CSP à nonce, testée en mode observation avant de bloquer.
---

## Pourquoi c'est important

Une application web passe son temps à afficher des données venues d'ailleurs : un pseudo, un commentaire, un terme de recherche, la réponse d'une API. Le **cross-site scripting** (**XSS**) se produit quand l'une de ces données est interprétée par le navigateur comme du code, au lieu d'être affichée comme du texte.

Ce code s'exécute alors comme s'il faisait partie de votre site. Il peut lire le contenu de la page ou le stockage local, et envoyer des requêtes avec les droits de la personne connectée.

Dans le **CWE Top 25** de 2025 (le classement des faiblesses logicielles les plus dangereuses publié par le MITRE), le XSS, référencé **CWE-79**, occupe la 1re place, juste devant l'injection SQL vue la semaine dernière. L'OWASP Top 10:2025 le range lui aussi dans la catégorie **A05, Injection**. La logique est la même : une donnée change de statut et devient une instruction.

## Comment ça marche

### Trois chemins d'arrivée

| Type | D'où vient la donnée | Où naît le défaut |
|---|---|---|
| **Stocké** | Enregistrée (base, fichier), puis servie aux visiteurs | À l'affichage |
| **Réfléchi** | Présente dans la requête (paramètre d'URL) et renvoyée dans la réponse | Côté serveur |
| **Basé sur le DOM** | Lue et réinjectée par le JavaScript de la page | Côté navigateur |

Le **DOM** (*Document Object Model*) est la représentation de la page que le JavaScript peut lire et modifier.

### Le contexte décide de la protection

La défense principale est l'**encodage en sortie** : au moment d'afficher, on transforme les caractères spéciaux pour que le navigateur les lise comme du texte. Par exemple, `<` devient `&lt;`. Mais la bonne transformation dépend de l'endroit où la donnée atterrit.

| Contexte | Protection adaptée |
|---|---|
| Texte entre deux balises | Encodage des entités HTML |
| Valeur d'attribut | Encodage, avec l'attribut **toujours entre guillemets** |
| Adresse dans un `href` | Vérifier le protocole autorisé, puis encoder |
| HTML mis en forme voulu | **Assainissement** (retrait des éléments dangereux) |
| Intérieur de `<script>` ou `<style>` | Ne pas y insérer de donnée non fiable |

### La CSP, le second filet

Une **politique de sécurité du contenu** (*Content Security Policy*, **CSP**) est une consigne envoyée par le serveur, en général dans un en-tête HTTP, qui limite ce que la page a le droit de charger et d'exécuter.

La forme recommandée est la **CSP stricte**, fondée sur un **nonce** (une valeur aléatoire à usage unique) ou sur un **hash** (une empreinte du contenu du script). Avec un nonce :

```text
Serveur : génère un nonce neuf pour CETTE réponse
  en-tête :  script-src 'nonce-abc123' ...
  page    :  <script nonce="abc123">   -> exécuté
             <script> sans nonce       -> refusé
```

La CSP ne corrige pas le bug : elle limite ses effets si un oubli passe à travers. L'OWASP insiste : elle ne doit pas être la seule défense.

## Mise en place pas à pas

Exemple testé avec **Node.js 22.23.5**, **Express 5.3.0** (framework web), **DOMPurify 3.5.1** (bibliothèque d'assainissement) et **jsdom 31.0.1** (un DOM simulé côté serveur, qui demande au moins Node 22.22.2 sur la branche 22).

```bash
mkdir demo-xss && cd demo-xss
npm init -y
npm install express@5.3.0 dompurify@3.5.1 jsdom@31.0.1
```

### 1. Une fonction par contexte

Créez `securite.mjs` :

```javascript
import createDOMPurify from "dompurify";
import { JSDOM } from "jsdom";

const ENTITES = { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#x27;" };

// Contexte : texte HTML ou valeur d'attribut entre guillemets, rien d'autre
export function echapper(valeur) {
  return String(valeur).replace(/[&<>"']/g, (c) => ENTITES[c]);
}

// Contexte : URL placée dans un href. L'encodage ne suffit pas.
export function lienSur(valeur) {
  try {
    const url = new URL(valeur);
    return ["https:", "http:"].includes(url.protocol) ? url.href : "#";
  } catch {
    return "#";
  }
}

const DOMPurify = createDOMPurify(new JSDOM("").window);

// Contexte : HTML riche voulu (éditeur de texte, Markdown converti)
export function assainir(html) {
  return DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ["p", "b", "i", "em", "strong", "ul", "ol", "li", "a"],
    ALLOWED_ATTR: ["href"],
  });
}
```

`echapper` sert ici à comprendre le mécanisme. Dans un vrai projet, laissez le moteur de gabarits ou le framework encoder automatiquement.

`lienSur` est nécessaire parce qu'une URL commençant par `javascript:` ne contient pas forcément de caractère à encoder, alors qu'elle désigne du code. On n'accepte donc qu'une **liste blanche** de protocoles.

### 2. Le serveur et sa CSP

Créez `serveur.mjs` :

```javascript
import { randomBytes } from "node:crypto";
import express from "express";
import { echapper, lienSur, assainir } from "./securite.mjs";

const app = express();

app.use((req, res, next) => {
  const nonce = randomBytes(16).toString("base64"); // neuf à chaque réponse
  res.locals.nonce = nonce;
  const politique = [
    `script-src 'nonce-${nonce}' 'strict-dynamic'`,
    "object-src 'none'",
    "base-uri 'none'",
    "frame-ancestors 'none'",
    "report-uri /rapports-csp",
  ].join("; ");
  const entete = process.env.CSP_BLOQUANTE === "1"
    ? "Content-Security-Policy"
    : "Content-Security-Policy-Report-Only";
  res.setHeader(entete, politique);
  next();
});

app.get("/", (req, res) => {
  const pseudo = req.query.pseudo ?? "visiteur";
  const site = req.query.site ?? "https://example.com";
  const bio = "<p>Je code en <strong>Java</strong>.</p>";
  res.send(`<!doctype html>
<meta charset="utf-8">
<h1>Profil de ${echapper(pseudo)}</h1>
<p><a href="${echapper(lienSur(site))}">Son site</a></p>
<section>${assainir(bio)}</section>
<p id="etat">script non exécuté</p>
<script nonce="${res.locals.nonce}">
  document.querySelector("#etat").textContent = "script autorisé exécuté";
</script>
<p id="temoin">bloqué</p>
<script>
  // script en ligne sans nonce : sert de témoin
  document.querySelector("#temoin").textContent = "exécuté";
</script>`);
});

app.post(
  "/rapports-csp",
  express.json({ type: "application/csp-report", limit: "10kb" }),
  (req, res) => {
    const r = req.body?.["csp-report"];
    console.log("Violation CSP :", r?.["effective-directive"], r?.["blocked-uri"]);
    res.sendStatus(204);
  },
);

app.listen(3000, () => console.log("http://localhost:3000"));
```

Les directives, une par une :

- `script-src` avec le nonce n'autorise que les scripts marqués ; `'strict-dynamic'` étend cette confiance aux scripts qu'ils chargent eux-mêmes.
- `object-src 'none'` interdit les contenus de type plugin.
- `base-uri 'none'` empêche une balise `<base>` de détourner les adresses relatives.
- `frame-ancestors 'none'` interdit d'afficher la page dans un cadre d'un autre document (protection contre le détournement de clic).
- `report-uri` indique où le navigateur signale les violations.

### 3. Observer, puis bloquer

Lancez `node serveur.mjs`, puis ouvrez `http://localhost:3000/?pseudo=Utilisez%20%3Cb%3E%20pour%20le%20gras`.

- Le titre affiche littéralement `Utilisez <b> pour le gras`. Sans `echapper`, `<b>` serait pris pour une balise : la donnée aurait modifié la page.
- Le témoin affiche `exécuté`, car on est en mode **Report-Only** (observation), mais le terminal signale `Violation CSP : script-src-elem inline`.

Arrêtez le serveur et relancez avec `CSP_BLOQUANTE=1 node serveur.mjs` (syntaxe bash). Le script marqué fonctionne toujours, le témoin reste sur `bloqué`.

En production, la directive moderne de signalement est `report-to`, associée à l'en-tête `Reporting-Endpoints`. `report-uri` est dépréciée, mais on déclare les deux tant que tous les navigateurs ne gèrent pas la nouvelle (le format des rapports diffère).

### 4. Côté navigateur

```javascript
const zone = document.querySelector("#bienvenue");
const nom = new URLSearchParams(location.search).get("nom") ?? "visiteur";

zone.textContent = `Bonjour ${nom}`; // sûr : tout reste du texte
// zone.innerHTML = `Bonjour ${nom}`; // à éviter : le texte serait lu comme du HTML
```

Les **Trusted Types** vont plus loin : avec la directive `require-trusted-types-for 'script'`, le navigateur refuse qu'une simple chaîne soit passée à `innerHTML` et à d'autres points sensibles. Il faut passer par une règle de votre code, qui doit elle-même assainir. D'après web.dev, la fonctionnalité est disponible dans tous les grands moteurs de navigateurs depuis février 2026 (statut *Baseline Newly available*) ; des versions plus anciennes peuvent encore l'ignorer.

### 5. Dans votre stack

- **React** encode les valeurs insérées dans le JSX. La porte de sortie s'appelle `dangerouslySetInnerHTML` : réservez-la à du HTML de confiance et assaini. React 19 bloque les URL `javascript:` dans `href` et `src`, sans remplacer votre propre validation.
- **Vue** encode `{{ }}` et les attributs liés. `v-html` contourne cette protection. Ne construisez jamais un gabarit Vue avec une saisie d'utilisateur.
- **Django** encode automatiquement dans les gabarits ; le filtre `safe` désactive cette protection. Depuis **Django 6.0** (3 décembre 2025), la CSP est intégrée. Réglage testé avec 6.1.4 :

```python
from django.utils.csp import CSP

MIDDLEWARE = [
    # ... vos middlewares existants
    "django.middleware.csp.ContentSecurityPolicyMiddleware",
]

SECURE_CSP_REPORT_ONLY = {
    "script-src": [CSP.NONCE, CSP.STRICT_DYNAMIC],
    "object-src": [CSP.NONE],
    "base-uri": [CSP.NONE],
}
```

Ajoutez `django.template.context_processors.csp` aux `context_processors`, puis écrivez `<script nonce="{{ csp_nonce }}">`. Pour bloquer, utilisez `SECURE_CSP`.

- **Spring Security** (documentation 7.2.0) n'ajoute **pas** de CSP par défaut. Dans votre `SecurityFilterChain`, voici un point de départ simple, en observation, qui n'autorise que les scripts servis par votre propre origine :

```java
http.headers(headers -> headers
    .contentSecurityPolicy(csp -> csp
        .policyDirectives("script-src 'self'; object-src 'none'; base-uri 'none'")
        .reportOnly()));
```

## Bonnes pratiques et pièges courants

- **Piège : filtrer à l'entrée et s'estimer protégé.** Valider reste utile, mais le contexte d'affichage n'est connu qu'à la sortie. Les données de votre base ou d'un service interne ne sont pas sûres par nature.
- **Piège : un attribut sans guillemets.** Même avec l'encodage automatique de Django, `<div {{ valeur }}>` reste dangereux.
- **Piège : modifier du HTML après l'avoir assaini.** On risque de réintroduire un défaut. Assainissez en dernier et tenez la bibliothèque à jour.
- **Piège : `'unsafe-inline'` ou `'unsafe-eval'` pour faire taire les erreurs.** Déplacez plutôt le code dans des scripts autorisés et remplacez les attributs `onclick` par `addEventListener`.
- **Piège : poser le nonce automatiquement sur toutes les balises `<script>`.** Un script injecté le recevrait aussi. Seul votre gabarit doit marquer vos scripts.
- **Piège : un nonce fixe ou mis en cache.** Il doit être imprévisible, différent à chaque réponse (128 bits ou plus recommandés). Pour des pages statiques, préférez une CSP à base de hash.
- **Préférer l'en-tête à la balise `<meta>`**, qui ne gère ni le mode observation ni `frame-ancestors`.
- **Ne pas compter sur un pare-feu applicatif** (WAF, un filtre placé devant le site) : il ne peut pas tout arrêter, notamment le XSS basé sur le DOM.

## En entretien

- **« Qu'est-ce qu'un XSS ? »** « C'est une donnée non fiable que le navigateur exécute comme du code de mon site. Elle peut être stockée, réfléchie par le serveur, ou injectée dans le DOM par le JavaScript. »
- **« Comment vous en protégez-vous ? »** « Je garde l'encodage automatique du framework, j'évite `innerHTML`, `dangerouslySetInnerHTML` et `v-html`, j'assainis le HTML riche et je valide les URL. J'ajoute ensuite une CSP stricte à nonce, d'abord en Report-Only. »
- **« React suffit-il ? »** « Il couvre le cas courant, pas les portes de sortie, ni toute la validation des URL, ni le code qui manipule le DOM directement. »

## Mini-exercice (15 minutes)

1. Montez la démo et vérifiez les deux modes de CSP.
2. Passez `?site=pas-une-url` et observez le lien obtenu. Autorisez ensuite le protocole `mailto:` en modifiant uniquement la liste blanche.
3. En mode bloquant, ajoutez à la page un bouton avec un attribut `onclick`. Constatez le refus, puis remplacez-le par `addEventListener` dans le script qui porte le nonce.
4. Dans un de vos projets, cherchez `innerHTML`, `dangerouslySetInnerHTML`, `v-html` et `|safe`. Pour chaque résultat, notez d'où vient la donnée et corrigez si nécessaire.

## Sources

- OWASP, Cross Site Scripting Prevention Cheat Sheet : https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- OWASP, Content Security Policy Cheat Sheet : https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
- OWASP Top 10:2025, A05 Injection : https://top10.owasp.org/2025/A05_2025-Injection/
- MITRE, 2025 CWE Top 25 : https://cwe.mitre.org/top25/archive/2025/2025_cwe_top25.html
- MDN, Cross-site scripting : https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS
- MDN, Content Security Policy : https://developer.mozilla.org/docs/Web/Security/CSP
- web.dev, CSP stricte : https://web.dev/articles/strict-csp
- web.dev, nouveautés Baseline de février 2026 : https://web.dev/blog/baseline-digest-feb-2026
- React, `dangerouslySetInnerHTML` : https://react.dev/reference/react-dom/components/common
- Vue.js, sécurité : https://vuejs.org/guide/best-practices/security.html
- Django, notes de version 6.0 : https://django.readthedocs.io/en/stable/releases/6.0.html
- Django, mise en place de la CSP : https://docs.djangoproject.com/en/stable/howto/csp/
- Spring Security, en-têtes de sécurité : https://docs.spring.io/spring-security/reference/servlet/exploits/headers.html
