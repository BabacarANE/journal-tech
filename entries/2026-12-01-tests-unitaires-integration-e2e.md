---
title: Tests unitaires, d'intégration et de bout en bout, qui vérifie quoi ?
date: 2026-12-01
track: bonnes-pratiques
topic: tests-unitaires-integration-e2e
level: débutant
reading: 10
summary: Trois niveaux de tests, trois questions différentes. Sur une mini application de suivi de candidatures, on écrit un test unitaire, un test d'intégration avec une vraie base et un parcours dans un vrai navigateur, avec Vitest, Supertest et Playwright.
---

## Pourquoi c'est important

Vous modifiez une règle de calcul, l'application démarre, la page que vous regardez fonctionne. Et trois jours plus tard, un utilisateur découvre qu'un autre écran est cassé. C'est une **régression** : quelque chose qui marchait et ne marche plus après un changement.

Un **test automatisé** est un programme qui exécute votre code et vérifie le résultat à votre place. La vérification elle-même s'appelle une **assertion** (« j'attends `true`, ai-je bien `true` ? »). Une fois écrits, les tests se relancent en une commande, à chaque modification, sans recliquer partout.

Tous les tests ne regardent pas la même chose. Certains vérifient une règle isolée, d'autres le dialogue entre le code et la base de données, d'autres le parcours complet d'un utilisateur. Savoir quel niveau choisir évite deux situations classiques : aucune confiance dans le code, ou une suite lente que plus personne ne lance.

## Comment ça marche

| Niveau | Question posée | Ce qui tourne vraiment | Coût |
|---|---|---|---|
| **Unitaire** | Cette règle est-elle juste ? | Une fonction ou une classe | Très rapide, panne facile à localiser |
| **Intégration** | Mes briques se parlent-elles ? | Le code avec une base, un système de fichiers, un autre service | Plus lent, plus de préparation |
| **De bout en bout** (E2E, *end-to-end*) | L'utilisateur peut-il faire ce qu'il veut ? | Navigateur, interface, serveur, base | Le plus lent, le plus fragile |

Le vocabulaire varie d'une équipe à l'autre. Pour certains, un test unitaire remplace toutes les dépendances par des **doublures** (de faux objets qui imitent les vrais, souvent appelés *mocks*) : on parle de test unitaire « solitaire ». Pour d'autres, il peut utiliser les vrais objets voisins : test « sociable ». Martin Fowler souligne d'ailleurs que les mots « unitaire » et « intégration » sont flous. En arrivant dans une équipe, demandez ce qu'ils recouvrent.

Sur les proportions, un repère revient souvent, la **pyramide des tests** : beaucoup de tests unitaires à la base, moins de tests d'intégration, très peu de tests E2E au sommet. En 2015, le blog des tests de Google proposait environ 70 / 20 / 10, en précisant que ce n'est qu'une première estimation et que le bon dosage dépend de l'équipe. Le même article explique pourquoi limiter les E2E : retour lent, échecs difficiles à diagnostiquer et tests **instables** (*flaky*, qui réussissent puis échouent sans que le code ait changé). La pyramide et le TDD feront l'objet de la prochaine leçon de ce parcours.

Quel que soit le niveau, un test se lit en trois temps, le schéma **Arrange, Act, Assert** : préparer les données, exécuter l'action, vérifier le résultat.

## Mise en place pas à pas

Notre exemple : suivre ses candidatures d'alternance. La règle métier : une candidature restée au statut « envoyée » doit être relancée à partir de 7 jours.

Versions publiées sur npm et utilisées ici : Express 5.3.0, better-sqlite3 13.2.0, Vitest 5.1.2, Supertest 7.3.2, Playwright 1.65.1. Il faut une version récente de Node.js 22 (au moins 22.12), 24 ou 26. Les tests unitaires et d'intégration ci-dessous ont été exécutés avec ces versions sur Node 22 ; le test E2E a été exécuté avec Playwright 1.63.0.

### Étape 0 : le projet

Créez un dossier avec ce `package.json` :

```json
{
  "name": "suivi-candidatures",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "test": "vitest run",
    "test:e2e": "playwright test"
  }
}
```

Puis installez les dépendances et le navigateur de test :

```bash
npm install express@5.3.0 better-sqlite3@13.2.0
npm install -D vitest@5.1.2 supertest@7.3.2 @playwright/test@1.65.1
npx playwright install --with-deps chromium
```

La règle métier vit seule dans `src/relance.js`. La date du jour est passée en paramètre : le test la choisit, son résultat ne dépend donc pas du calendrier.

```javascript
const UN_JOUR_MS = 24 * 60 * 60 * 1000;
export const DELAI_RELANCE_JOURS = 7;

export function doitRelancer(candidature, aujourdHui) {
  if (candidature.statut !== 'envoyee') return false;
  const ecartMs = new Date(aujourdHui) - new Date(candidature.dateEnvoi);
  return ecartMs / UN_JOUR_MS >= DELAI_RELANCE_JOURS;
}
```

La base SQLite, dans `src/db.js` :

```javascript
import Database from 'better-sqlite3';

export function ouvrirBase(chemin) {
  const db = new Database(chemin);
  db.exec(`CREATE TABLE IF NOT EXISTS candidatures (
    id INTEGER PRIMARY KEY,
    entreprise TEXT NOT NULL,
    dateEnvoi TEXT NOT NULL,
    statut TEXT NOT NULL DEFAULT 'envoyee'
  )`);
  return db;
}
```

L'API, dans `src/app.js`. Elle **reçoit** la base au lieu de la créer, et ne démarre pas le serveur : deux choix qui la rendent testable.

```javascript
import express from 'express';
import { doitRelancer } from './relance.js';

export function creerApp(db) {
  const app = express();
  app.use(express.json());
  app.use(express.static('public'));

  app.post('/api/candidatures', (req, res) => {
    const entreprise = String(req.body?.entreprise ?? '').trim();
    const dateEnvoi = req.body?.dateEnvoi;
    if (!entreprise || !/^\d{4}-\d{2}-\d{2}$/.test(dateEnvoi)) {
      return res.status(400).json({ erreur: 'champs obligatoires' });
    }
    const { lastInsertRowid } = db
      .prepare('INSERT INTO candidatures (entreprise, dateEnvoi) VALUES (?, ?)')
      .run(entreprise, dateEnvoi);
    res.status(201).json({ id: lastInsertRowid, entreprise, dateEnvoi });
  });

  app.get('/api/candidatures', (req, res) => {
    const aujourdHui = new Date().toISOString().slice(0, 10);
    const lignes = db.prepare('SELECT * FROM candidatures ORDER BY id').all();
    res.json(lignes.map((c) => ({ ...c, aRelancer: doitRelancer(c, aujourdHui) })));
  });

  return app;
}
```

Le démarrage, dans `src/server.js` :

```javascript
import { creerApp } from './app.js';
import { ouvrirBase } from './db.js';

const db = ouvrirBase(process.env.DB_PATH ?? 'candidatures.db');
creerApp(db).listen(3000, () => console.log('http://localhost:3000'));
```

Et l'interface minimale, dans `public/index.html` :

```html
<!doctype html>
<html lang="fr">
<meta charset="utf-8">
<title>Suivi des candidatures</title>
<form>
  <label>Entreprise <input name="entreprise" required></label>
  <label>Date d'envoi <input name="dateEnvoi" type="date" required></label>
  <button>Ajouter</button>
</form>
<ul></ul>
<script>
  const form = document.querySelector('form');
  const liste = document.querySelector('ul');

  async function afficher() {
    const candidatures = await (await fetch('/api/candidatures')).json();
    liste.replaceChildren(...candidatures.map((c) => {
      const li = document.createElement('li');
      li.textContent = c.entreprise + (c.aRelancer ? ' (à relancer)' : '');
      return li;
    }));
  }

  form.addEventListener('submit', async (event) => {
    event.preventDefault();
    await fetch('/api/candidatures', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(Object.fromEntries(new FormData(form))),
    });
    form.reset();
    await afficher();
  });

  afficher();
</script>
```

### Étape 1 : le test unitaire

Ajoutez d'abord `vitest.config.js` à la racine. Par défaut, Vitest prend les fichiers dont le nom contient `.test.` ou `.spec.` ; on le limite au dossier `tests` pour qu'il n'attrape pas les tests Playwright.

```javascript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: { include: ['tests/**/*.test.js'] },
});
```

Fichier `tests/unit/relance.test.js` : on vise la **frontière** de la règle (6 jours, 7 jours) et un cas d'exclusion.

```javascript
import { describe, expect, test } from 'vitest';
import { doitRelancer } from '../../src/relance.js';

const envoyee = { statut: 'envoyee', dateEnvoi: '2026-11-20' };

describe('doitRelancer', () => {
  test('pas de relance au bout de 6 jours', () => {
    expect(doitRelancer(envoyee, '2026-11-26')).toBe(false);
  });

  test('relance à partir de 7 jours', () => {
    expect(doitRelancer(envoyee, '2026-11-27')).toBe(true);
  });

  test("pas de relance si l'entreprise a refusé", () => {
    const refusee = { ...envoyee, statut: 'refusee' };
    expect(doitRelancer(refusee, '2026-12-15')).toBe(false);
  });
});
```

Si vous remplacez `>=` par `>` dans la règle, le test « à partir de 7 jours » échoue et affiche la valeur attendue et la valeur reçue.

### Étape 2 : le test d'intégration

Ici, on ne simule pas la base : on en ouvre une **vraie**, en mémoire (`:memory:`), neuve avant chaque test. **Supertest** envoie des requêtes HTTP à l'application Express sans que vous ayez à choisir un port ni à lancer le serveur. Fichier `tests/integration/candidatures.test.js` :

```javascript
import request from 'supertest';
import { beforeEach, expect, test } from 'vitest';
import { creerApp } from '../../src/app.js';
import { ouvrirBase } from '../../src/db.js';

let app;

beforeEach(() => {
  app = creerApp(ouvrirBase(':memory:'));
});

test('une candidature enregistrée est relue depuis la base', async () => {
  await request(app)
    .post('/api/candidatures')
    .send({ entreprise: 'Acme', dateEnvoi: '2020-01-06' })
    .expect(201);

  const reponse = await request(app).get('/api/candidatures').expect(200);

  expect(reponse.body).toMatchObject([{ entreprise: 'Acme', aRelancer: true }]);
});

test('une entreprise vide est refusée', async () => {
  await request(app)
    .post('/api/candidatures')
    .send({ entreprise: '   ', dateEnvoi: '2026-12-01' })
    .expect(400);
});
```

Ce test attrape ce que le test unitaire ne voit pas : une faute dans le SQL, une route mal nommée, un JSON non décodé. Lancez les deux niveaux avec `npm test` : vous devez obtenir 5 tests réussis.

### Étape 3 : le test de bout en bout

**Playwright** pilote un vrai navigateur. Dans `playwright.config.js`, l'option `webServer` démarre l'application avant les tests et attend que l'adresse réponde.

```javascript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  use: { baseURL: 'http://localhost:3000' },
  webServer: {
    command: 'npm start',
    url: 'http://localhost:3000',
    env: { DB_PATH: ':memory:' },
    reuseExistingServer: false,
  },
});
```

Fichier `e2e/candidatures.spec.js` :

```javascript
import { expect, test } from '@playwright/test';

test('je peux ajouter une candidature et la retrouver', async ({ page }) => {
  await page.goto('/');

  await page.getByLabel('Entreprise').fill('Acme');
  await page.getByLabel("Date d'envoi").fill('2020-01-06');
  await page.getByRole('button', { name: 'Ajouter' }).click();

  await expect(page.getByRole('listitem')).toHaveText('Acme (à relancer)');
  await page.reload();
  await expect(page.getByRole('listitem')).toHaveText('Acme (à relancer)');
});
```

Lancez `npm run test:e2e`. Le test désigne les éléments comme un utilisateur les voit (libellé, rôle « bouton »), et non par une classe CSS qui changera au prochain redesign. Le `reload` vérifie que la donnée vient bien du serveur. Pour observer l'exécution, ajoutez `--ui` ou `--headed` à `npx playwright test`.

## Bonnes pratiques et pièges courants

- **Tester un comportement, pas l'implémentation.** Un test qui casse parce que vous avez renommé une variable interne vous freine sans vous protéger.
- **Rendre les tests indépendants.** Chacun prépare ses données ; aucun ne compte sur le précédent. D'où la base neuve dans `beforeEach`.
- **Maîtriser le temps et le hasard.** Passez la date en paramètre. Notre exemple E2E utilise une date de 2020 pour que « à relancer » reste vrai.
- **Ne pas abuser des mocks.** Si tout est simulé, vous testez vos simulations, pas votre application.
- **Ne jamais viser la base de production.** Les tests créent et suppriment des données : utilisez une base jetable.
- **Ne pas tout tester en E2E.** Les cas limites (6 ou 7 jours, statut refusé) se vérifient en bas, là où c'est rapide. L'E2E garde les parcours essentiels.
- **Quand un bug apparaît,** écrivez d'abord un test qui le reproduit, au niveau le plus bas possible, puis corrigez.
- **Ne pas confondre couverture et qualité.** La **couverture** indique le code exécuté pendant les tests, pas que les bonnes assertions ont été faites.

## En entretien

- **« Quelle différence entre test unitaire, d'intégration et E2E ? »** « L'unitaire vérifie une règle isolée, très vite. L'intégration vérifie que mon code dialogue correctement avec une base ou un service. L'E2E rejoue un parcours utilisateur dans un navigateur. J'en écris beaucoup en bas et peu en haut, parce que les E2E sont plus lents et plus difficiles à diagnostiquer. »
- **« Quand utilisez-vous un mock ? »** « Quand la dépendance est lente, payante ou imprévisible, comme un service de paiement ou d'envoi d'e-mails. Pour ma base, je préfère souvent un test d'intégration avec une vraie base jetable. »
- **« Que faites-vous d'un test instable ? »** « Je cherche la cause : donnée partagée, dépendance à l'heure, attente fixe. Je ne le relance pas jusqu'à ce qu'il passe, sinon l'équipe cesse de croire la suite. »

Adaptez ces réponses à ce que vous avez réellement pratiqué. Pensez aussi aux équivalents dans vos autres stacks (JUnit et les tests Spring Boot, le module de test de Django) : le raisonnement par niveaux reste le même.

## Mini-exercice

En 15 minutes, à partir du projet ci-dessus, ajoutez une règle : une candidature au statut `entretien` ne doit jamais être relancée.

1. Écrivez le test unitaire correspondant. Réussit-il déjà ? Pourquoi ?
2. Ajoutez un test d'intégration : un `POST` avec la date `01/12/2026` doit répondre 400.
3. Cassez volontairement la requête `INSERT` (renommez une colonne). Quel niveau de test le détecte, et lequel reste au vert ?

La troisième question est la plus instructive : elle montre concrètement ce que chaque niveau protège.

## Sources

- [Ham Vocke, The Practical Test Pyramid, martinfowler.com (2018)](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Martin Fowler, On the Diverse And Fantastical Shapes of Testing (2021)](https://martinfowler.com/articles/2021-test-shapes.html)
- [Mike Wacker, Just Say No to More End-to-End Tests, Google Testing Blog (2015)](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)
- [Vitest, guide de démarrage](https://vitest.dev/guide/)
- [Playwright, installation et exécution des tests](https://playwright.dev/docs/intro)
- [Supertest sur npm (README)](https://www.npmjs.com/package/supertest)
