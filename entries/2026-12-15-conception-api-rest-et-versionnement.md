---
title: Concevoir une API REST qui dure, du contrat HTTP au versionnement
date: 2026-12-15
track: bonnes-pratiques
topic: conception-api-rest-et-versionnement
level: intermédiaire
reading: 11
summary: Bien choisir les verbes et les codes HTTP, empêcher deux utilisateurs de s'écraser, puis faire évoluer l'API sans casser les clients existants, avec un exemple testé sous Express 5.
---

## Pourquoi c'est important

Une **API** (interface de programmation) est un **contrat** entre votre serveur et ses **clients** : une application React, une appli mobile, le script d'un partenaire. Une fois publiée, vous ne maîtrisez plus qui s'appuie dessus. Renommer un champ « pour faire plus propre » peut suffire à casser une application que vous n'avez jamais vue.

Concevoir une API, c'est donc répondre à deux questions : comment la rendre **prévisible** dès le premier jour, et comment la **faire évoluer** ensuite ? La leçon sur [les API REST avec Spring Boot](../2026-11-30-spring-boot-api-rest-controleurs-et-validation/) montrait comment valider les entrées. Ici, on prend du recul sur la conception, valable quel que soit le langage.

## Comment ça marche

### Des ressources et des verbes

En style **REST**, on expose des **ressources** (des noms : des offres, des candidatures) identifiées par des URL, et on agit dessus avec les méthodes HTTP. On écrit `GET /offres/7`, pas `GET /recupererOffre?id=7`.

La norme HTTP (RFC 9110) donne deux propriétés à connaître. Une méthode est **sûre** si elle est essentiellement en lecture seule. Elle est **idempotente** si envoyer dix fois la même requête a le même effet voulu qu'une seule.

| Méthode | Usage | Sûre | Idempotente |
|---|---|---|---|
| `GET` | lire | oui | oui |
| `POST` | créer, déclencher un traitement | non | non |
| `PUT` | créer ou remplacer en entier | non | oui |
| `PATCH` | modifier en partie | non | non |
| `DELETE` | supprimer | non | oui |

L'enjeu est concret : après une coupure réseau, un client peut rejouer un `PUT` sans crainte, mais rejouer un `POST` risque de créer un doublon.

### Des codes qui disent la vérité

| Code | Signification |
|---|---|
| 200 / 201 / 204 | succès / créé (avec l'en-tête `Location`) / succès sans contenu |
| 400 | requête mal formée |
| 401 / 403 | identifiants absents ou invalides / accès refusé |
| 404 | ressource introuvable |
| 409 | conflit avec l'état actuel de la ressource |
| 412 / 428 | précondition fausse / précondition exigée |
| 415 / 422 | format non pris en charge / contenu compris mais inapplicable |

Pour le corps des erreurs, la **RFC 9457** définit un format standard, `application/problem+json`, avec les champs `type`, `title`, `status`, `detail` et `instance`.

### Qu'est-ce qui casse un client ?

GitHub, qui versionne son API REST, publie une distinction très réutilisable :

| Changement compatible | Changement cassant |
|---|---|
| ajouter une route | supprimer une route |
| ajouter un paramètre facultatif | ajouter un paramètre obligatoire |
| ajouter un champ dans la réponse | renommer ou retirer un champ |
| ajouter une valeur possible à une énumération | changer un type, durcir une validation |

La règle pratique : **ajoutez librement, mais ne créez une nouvelle version que pour casser**. Cela suppose des clients qui ignorent les champs inconnus.

### Où mettre le numéro de version ?

| Stratégie | Exemple | À retenir |
|---|---|---|
| Chemin | `/api/v2/offres` | très visible, facile à tester |
| En-tête | `API-Version: 2` | URL stables, mais moins visible |
| Paramètre | `/offres?version=2` | simple, à ne pas oublier |
| Type de média | paramètre dans `Accept` | précis, plus technique |

Aucune n'est « la bonne » : l'important est d'en choisir une et de s'y tenir. GitHub, par exemple, utilise un en-tête `X-GitHub-Api-Version` dont la valeur est une date, et maintient une version au moins 24 mois après la sortie de la suivante.

## Mise en place pas à pas

On construit une petite API d'offres d'alternance. Versions : **Express 5.3.0** (framework web pour Node.js), testé avec Node 22.

```bash
mkdir api-offres && cd api-offres
npm init -y
npm pkg set type=module
npm install express@5.3.0
```

Les trois blocs suivants se placent à la suite dans `app.js`.

### Étape 1 : le socle et la lecture

```javascript
import express from 'express';
import { STATUS_CODES } from 'node:http';

const app = express();
app.use(express.json());

const offres = new Map([
  [1, { id: 1, titre: 'Alternance fullstack', entreprise: { nom: 'Acme', ville: 'Paris' }, version: 1 }],
  [2, { id: 2, titre: 'Alternance data analyst', entreprise: { nom: 'Globex', ville: 'Lyon' }, version: 1 }],
]);
let dernierId = 2;

// Erreurs au format standard « problem details » (RFC 9457)
const probleme = (res, status, detail) =>
  res.status(status)
    .type('application/problem+json')
    .json({ title: STATUS_CODES[status], status, detail });

const etag = (offre) => `"offre-${offre.id}-v${offre.version}"`;

function routesOffres(representer) {
  const router = express.Router();

  router.get('/', (req, res) => {
    const limite = Math.min(Math.max(Number(req.query.limite) || 20, 1), 100);
    const apres = Number(req.query.apres) || 0;
    const restantes = [...offres.values()].filter((o) => o.id > apres);
    const page = restantes.slice(0, limite);
    res.json({
      donnees: page.map(representer),
      suivant: restantes.length > limite ? page.at(-1).id : null,
    });
  });

  router.get('/:id', (req, res) => {
    const offre = offres.get(Number(req.params.id));
    if (!offre) return probleme(res, 404, 'Offre introuvable');
    res.set('ETag', etag(offre)).json(representer(offre));
  });

  return router;
}
```

La liste est **paginée** dès le départ : sans cela, elle grossit jusqu'à devenir inutilisable, et ajouter la pagination plus tard casserait les clients. Ici, le client passe `?apres=` avec la valeur `suivant` reçue : c'est une pagination par **curseur**.

### Étape 2 : deux versions d'une même donnée

Besoin nouveau : connaître la ville. Le champ `entreprise`, jusque-là une chaîne, devient un objet. C'est un changement cassant, donc une **v2**. Les données restent uniques : seule la **représentation** diffère.

```javascript
// v1 (dépréciée) : « entreprise » est une simple chaîne
const v1 = (o) => ({ id: o.id, titre: o.titre, entreprise: o.entreprise.nom });
// v2 : « entreprise » devient un objet, ce qui casse les clients de la v1
const v2 = (o) => ({ id: o.id, titre: o.titre, entreprise: o.entreprise });

const depreciation = (req, res, next) => {
  res.set({
    Deprecation: `@${Date.parse('2026-12-15T00:00:00Z') / 1000}`,
    Sunset: new Date('2027-06-30T23:59:59Z').toUTCString(),
    Link: '<https://example.com/migration-v2>; rel="deprecation"',
  });
  next();
};
```

Une version **dépréciée** fonctionne encore mais ne devrait plus être utilisée. Deux en-têtes l'annoncent aux machines : `Deprecation` (RFC 9745, date au format `@` suivi d'un horodatage Unix) et `Sunset` (RFC 8594, date à partir de laquelle la ressource risque de ne plus répondre). Le lien `rel="deprecation"` renvoie vers le guide de migration.

### Étape 3 : écrire sans s'écraser

Alice et Bruno ouvrent la même offre. Alice enregistre, puis Bruno enregistre sa copie périmée : la modification d'Alice disparaît. C'est le problème de la **mise à jour perdue**.

La parade s'appelle un **ETag** : une étiquette qui identifie une version de la ressource. Le client la renvoie dans `If-Match`, et le serveur n'écrit que si elle correspond encore.

```javascript
const apiV2 = routesOffres(v2);

apiV2.post('/', (req, res) => {
  if (!req.is('application/json')) return probleme(res, 415, 'Envoyez du JSON');
  const { titre, entreprise } = req.body;
  if (!titre?.trim?.() || !entreprise?.nom?.trim?.()) {
    return probleme(res, 422, 'titre et entreprise.nom sont obligatoires');
  }
  const offre = {
    id: ++dernierId,
    titre: titre.trim(),
    entreprise: { nom: entreprise.nom.trim(), ville: entreprise.ville ?? null },
    version: 1,
  };
  offres.set(offre.id, offre);
  res.status(201)
    .location(`/api/v2/offres/${offre.id}`)
    .set('ETag', etag(offre))
    .json(v2(offre));
});

apiV2.patch('/:id', (req, res) => {
  const offre = offres.get(Number(req.params.id));
  if (!offre) return probleme(res, 404, 'Offre introuvable');
  if (!req.is('application/json')) return probleme(res, 415, 'Envoyez du JSON');

  const attendu = req.get('If-Match');
  if (!attendu) return probleme(res, 428, 'En-tête If-Match obligatoire');
  if (attendu !== etag(offre)) {
    return probleme(res, 412, 'L’offre a changé : relisez-la avant de modifier');
  }

  const { titre } = req.body;
  if (!titre?.trim?.()) return probleme(res, 422, 'titre est obligatoire');

  offre.titre = titre.trim();
  offre.version += 1;
  res.set('ETag', etag(offre)).json(v2(offre));
});

app.use('/api/v1/offres', depreciation, routesOffres(v1));
app.use('/api/v2/offres', apiV2);

// Filet de sécurité : JSON illisible (400) ou panne inattendue (500)
app.use((err, req, res, next) => {
  const status = err.status ?? 500;
  if (status >= 500) console.error(err);
  probleme(res, status, status < 500 ? 'Requête illisible' : 'Erreur interne');
});

app.listen(3000, () => console.log('API sur http://localhost:3000'));
```

Pour rester court, la v1 n'expose ici que la lecture, et la comparaison de `If-Match` ne gère qu'une seule étiquette (la norme autorise aussi une liste ou `*`).

### Étape 4 : essayer

Lancez `node app.js`, puis, dans un second terminal :

```bash
# Comparez les deux représentations et leurs en-têtes
curl -i http://localhost:3000/api/v1/offres/1
curl -i http://localhost:3000/api/v2/offres/1

# Lancez deux fois cette commande : 200, puis 412
curl -i -X PATCH http://localhost:3000/api/v2/offres/1 \
  -H 'Content-Type: application/json' \
  -H 'If-Match: "offre-1-v1"' \
  -d '{"titre": "Alternance React"}'
```

La première modification fait passer l'offre en version 2 : l'étiquette `v1` est désormais périmée, d'où le 412. Sans `If-Match`, vous obtenez 428.

## Bonnes pratiques et pièges courants

- **Compter sur l'ETag automatique pour écrire.** Express en génère par défaut des **faibles** (préfixe `W/`). Or `If-Match` exige une comparaison **forte**, qu'une étiquette faible ne satisfait jamais. D'où notre ETag calculé à la main.
- **Oublier qu'Express 5 laisse `req.body` à `undefined`** quand aucun corps n'est analysé (Express 4 donnait `{}`). Le contrôle du `Content-Type` évite un plantage à la déstructuration.
- **Répondre 200 à une erreur.** Le client, les caches et la supervision croient que tout va bien.
- **Croire que `POST` est rejouable.** Un en-tête `Idempotency-Key` est proposé pour que le serveur reconnaisse un doublon : à ce jour, c'est un brouillon de l'IETF, pas encore une norme.
- **Exposer directement les tables.** Votre schéma de base doit pouvoir changer sans toucher au contrat. Ici, `version` reste interne.
- **Multiplier les versions.** Chacune se teste, se sécurise et se documente. Annoncez une date de fin et mesurez qui appelle encore l'ancienne.
- **Documenter à la main dans un coin.** La spécification **OpenAPI** (version 3.2.1 à ce jour) décrit l'API dans un fichier lisible par les outils : documentation, clients générés, tests. Gardez-le dans le dépôt et relisez-le avec le code.
- **Côté Java**, Spring Framework 7 intègre le versionnement : attribut `version` sur `@GetMapping` et ses cousins, version lue dans un en-tête, un paramètre, le type de média ou le chemin, et en-têtes de dépréciation pris en charge. Inutile de le réécrire.

## En entretien

- **« Comment faites-vous évoluer une API sans casser les clients ? »** « Je privilégie les ajouts compatibles. Pour un changement cassant, je publie une nouvelle version, j'annonce la dépréciation de l'ancienne avec une date et un guide de migration, et je la retire après avoir vérifié l'usage. »
- **« Différence entre `PUT`, `PATCH` et `POST` ? »** « `PUT` remplace la ressource et il est idempotent. `PATCH` la modifie en partie, sans garantie d'idempotence. `POST` crée ou déclenche un traitement, et le rejouer peut créer un doublon. »
- **« Comment éviter que deux utilisateurs s'écrasent ? »** « Avec un verrouillage optimiste : le serveur renvoie un ETag, le client le remet dans `If-Match`, et une version périmée reçoit un 412. » *Verrouillage optimiste* signifie qu'on ne bloque personne, on détecte le conflit au moment d'écrire.

## Mini-exercice (15 minutes)

1. Ajoutez `DELETE /api/v2/offres/:id` : 204 en cas de succès, 404 si l'offre n'existe pas, et `If-Match` obligatoire (428, puis 412).
2. Classez ces trois évolutions en « compatible » ou « cassante », avec une phrase de justification : ajouter `typeContrat` dans la réponse ; renommer `titre` en `intitule` ; rendre `entreprise.ville` obligatoire à la création.
3. Bonus : appelez `/api/v2/offres?limite=1`, puis récupérez la page suivante grâce à `suivant`.

## Sources

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 5789, méthode PATCH](https://www.rfc-editor.org/rfc/rfc5789.txt)
- [RFC 6585, codes de statut additionnels (428)](https://www.rfc-editor.org/info/rfc6585/)
- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [RFC 9745, en-tête Deprecation](https://www.rfc-editor.org/rfc/rfc9745.html)
- [RFC 8594, en-tête Sunset](https://rfc-editor.org/rfc/rfc8594)
- [GitHub Docs, versions de l'API REST](https://docs.github.com/en/rest/about-the-rest-api/api-versions)
- [Express, migrer vers la version 5](https://expressjs.com/en/guide/migrating-5/)
- [Express 5, réglages de l'application (etag)](https://expressjs.com/en/5x/api/application/)
- [Spring Framework, API Versioning](https://docs.spring.io/spring-framework/reference/web/webmvc-versioning.html)
- [Spring Framework, attribut version des mappings](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)
- [IETF, brouillon Idempotency-Key](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [OpenAPI Specification, dernière version](https://spec.openapis.org/oas/latest.html)
