---
title: Pyramide des tests et TDD, combien de tests et dans quel ordre les écrire ?
date: 2026-12-08
track: bonnes-pratiques
topic: pyramide-des-tests-et-tdd
level: intermédiaire
reading: 9
summary: La pyramide répond à « combien de tests de chaque sorte ? », le TDD à « dans quel ordre les écrire ? ». On suit un cycle rouge, vert, refactorisation sur un petit générateur d'adresses web, avec Vitest, puis on règle la pyramide dans les scripts du projet.
---

## Pourquoi c'est important

La leçon précédente distinguait trois niveaux de tests : unitaire, intégration, de bout en bout. Deux questions restent ouvertes dès qu'on travaille sur un vrai projet. **Combien** de tests de chaque niveau faut-il ? Et **quand** les écrire, avant le code, après, ou « quand on aura le temps » ?

La première question trouve sa réponse dans la **pyramide des tests**. La seconde dans le **TDD** (*Test-Driven Development*, développement piloté par les tests). Les deux visent le même but : une suite de tests rapide, fiable, que l'équipe lance sans réfléchir. Une suite lente ou instable finit ignorée, et un code sans filet de sécurité se modifie avec la peur au ventre.

## Comment ça marche

### La pyramide

Selon Martin Fowler, l'idée vient de Mike Cohn, qui l'a décrite dans son livre *Succeeding with Agile* (2009). Le principe : écrire **beaucoup plus de tests de bas niveau** que de tests qui traversent toute l'application par l'interface. Les tests d'interface sont lents, coûteux à écrire et fragiles ; ceux de bas niveau sont rapides et localisent précisément une panne.

```
        /  E2E  \        peu : parcours essentiels
       /----------\
      / Intégration \    quelques-uns : les frontières
     /----------------\
    /     Unitaires     \   beaucoup : règles et cas limites
```

Fowler précise un point : la pyramide a surtout une valeur de repère, car chacun met derrière « unitaire » et « intégration » un sens différent. Il conseille de demander à son interlocuteur ce qu'il entend par ces mots avant de débattre.

### Les autres formes

En 2021, deux formes concurrentes ont fait parler : le **nid d'abeille** (*honeycomb*) et le **trophée** de Kent C. Dodds. Le trophée a quatre étages : analyse statique (linter, typage), unitaire, intégration, bout en bout, avec l'intégration comme étage le plus large. Son argument : plus un test ressemble à l'usage réel du logiciel, plus il donne de confiance. Fowler observe que le désaccord tient en grande partie aux définitions, et que le vrai sujet est la **qualité** des tests : rapides, fiables, avec des échecs qui disent clairement ce qui cloche.

### Une définition mesurable

Pour échapper au flou des mots, Google a publié en 2010 (Simon Stewart) une classification par **taille**, fondée sur ce qu'un test a le droit de faire :

| Taille | Réseau | Base de données | Système de fichiers | Durée maximale |
|---|---|---|---|---|
| Petit | non | non | non | 60 s |
| Moyen | localhost seulement | oui | oui | 300 s |
| Grand | oui | oui | oui | 900 s et plus |

Un petit test correspond à peu près à un test unitaire, un moyen à un test d'intégration, un grand à un test de bout en bout. L'intérêt : une règle **vérifiable par machine**, pas une opinion.

### Le TDD

Le TDD a été développé par Kent Beck à la fin des années 1990, dans le cadre de l'Extreme Programming. Le cycle :

1. **Rouge** : écrire un test pour le prochain petit comportement, et le voir échouer.
2. **Vert** : écrire juste assez de code pour qu'il passe.
3. **Refactorisation** : améliorer la structure (code neuf et ancien) sans changer le comportement, tests au vert.

Dans sa description « canonique », Beck détaille cinq étapes : lister les scénarios à couvrir, transformer **un seul** élément de la liste en test exécutable, faire passer ce test et les précédents, refactoriser si besoin, puis recommencer jusqu'à épuiser la liste. Le TDD n'est donc **pas** « écrire tous les tests avant le code » : Beck cite d'ailleurs cette pratique parmi les erreurs. Fowler ajoute que négliger la refactorisation est la façon la plus courante de gâcher le TDD.

## Mise en place pas à pas

Exemple : une fonction `slugifier` qui transforme le titre d'une offre en **slug** (la partie lisible d'une adresse web, comme `alternance-data-analyst`). Versions : Vitest 5.1.2 (Node.js 22.12 ou plus récent ; testé avec Node 22).

```bash
mkdir tdd-slug && cd tdd-slug
npm init -y
npm install -D vitest@5.1.2
mkdir -p src tests/unit tests/integration
```

Dans `package.json`, ajoutez `"type": "module"` et ces scripts. Ils matérialisent la pyramide : on lance le niveau bas en permanence, les niveaux hauts moins souvent.

```json
{
  "type": "module",
  "scripts": {
    "test": "vitest run",
    "test:unit": "vitest run tests/unit",
    "test:integration": "vitest run tests/integration",
    "test:watch": "vitest"
  }
}
```

### Liste de scénarios

Avant de coder, une liste sur papier : minuscules ; espaces remplacés par des tirets ; accents retirés ; ponctuation et tirets superflus supprimés.

### Cycle 1 : rouge, puis vert

Premier test, dans `tests/unit/slug.test.js`, avec une fonction qui ne fait encore rien (`return undefined`) :

```javascript
import { expect, test } from 'vitest';
import { slugifier } from '../../src/slug.js';

test('met en minuscules', () => {
  expect(slugifier('Alternance')).toBe('alternance');
});
```

`npm run test:unit` échoue : « expected undefined to be 'alternance' ». C'est le rouge, et il est utile : il prouve que le test peut échouer. Le plus petit code qui le fait passer, dans `src/slug.js` :

```javascript
export function slugifier(texte) {
  return texte.toLowerCase();
}
```

### Cycle 2 : les espaces

Ajoutez le test, il échoue, puis ajustez le code.

```javascript
test('remplace les espaces par des tirets', () => {
  expect(slugifier('Data Analyst')).toBe('data-analyst');
});
```

```javascript
export function slugifier(texte) {
  return texte.toLowerCase().replaceAll(' ', '-');
}
```

### Cycle 3 : les accents

```javascript
test('retire les accents', () => {
  expect(slugifier('Développeur à Paris')).toBe('developpeur-a-paris');
});
```

Astuce : `normalize('NFD')` décompose « é » en « e » plus un accent séparé, que `\p{Diacritic}` permet de retirer.

```javascript
export function slugifier(texte) {
  return texte
    .normalize('NFD')
    .replace(/\p{Diacritic}/gu, '')
    .toLowerCase()
    .replaceAll(' ', '-');
}
```

### Cycle 4 : la ponctuation

```javascript
test('supprime la ponctuation et les tirets en trop', () => {
  expect(slugifier('  Alternance : Data Analyst (H/F) !  ')).toBe('alternance-data-analyst-h-f');
});
```

Ici, plutôt que d'empiler des rustines, on généralise : tout groupe de caractères qui n'est pas une lettre ou un chiffre devient un seul tiret, et les tirets aux extrémités disparaissent.

```javascript
export function slugifier(texte) {
  return texte
    .normalize('NFD')
    .replace(/\p{Diacritic}/gu, '')
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '');
}
```

C'est le moment où la suite montre sa valeur : on remplace une étape de la fonction, et les trois premiers tests confirment en quelques millisecondes que rien n'a été cassé. Vérifiez : `npm run test:unit` affiche 4 tests réussis.

### Le niveau du dessus : un test d'intégration

Deux fonctions qui coopèrent avec un vrai fichier relèvent d'un test « moyen » au sens de Google. `src/annonces.js` ajoute un numéro si le slug existe déjà :

```javascript
import { existsSync, readFileSync, writeFileSync } from 'node:fs';
import { slugifier } from './slug.js';

export function publierAnnonce(chemin, titre) {
  const annonces = existsSync(chemin) ? JSON.parse(readFileSync(chemin, 'utf8')) : [];
  const base = slugifier(titre);
  let slug = base;
  for (let n = 2; annonces.some((a) => a.slug === slug); n++) slug = `${base}-${n}`;
  annonces.push({ titre, slug });
  writeFileSync(chemin, JSON.stringify(annonces, null, 2));
  return slug;
}
```

Et son test, dans `tests/integration/annonces.test.js`, sur un dossier temporaire jetable :

```javascript
import { mkdtempSync, readFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { expect, test } from 'vitest';
import { publierAnnonce } from '../../src/annonces.js';

test('deux annonces au même titre reçoivent des adresses différentes', () => {
  const chemin = join(mkdtempSync(join(tmpdir(), 'annonces-')), 'annonces.json');

  expect(publierAnnonce(chemin, 'Développeur Fullstack')).toBe('developpeur-fullstack');
  expect(publierAnnonce(chemin, 'Développeur Fullstack')).toBe('developpeur-fullstack-2');

  const enregistrees = JSON.parse(readFileSync(chemin, 'utf8'));
  expect(enregistrees.map((a) => a.slug)).toEqual(['developpeur-fullstack', 'developpeur-fullstack-2']);
});
```

`npm test` doit afficher 2 fichiers et 5 tests réussis. Notez la répartition : quatre tests sur la règle de transformation, un seul sur la coopération avec le fichier. C'est la pyramide en miniature.

## Bonnes pratiques et pièges courants

- **Un seul test rouge à la fois.** Si vous écrivez toute la liste en tests d'un coup, vous ne savez plus quel code répond à quel test.
- **Ne jamais sauter le rouge.** Un test qui n'a jamais échoué ne prouve pas qu'il détecte quoi que ce soit.
- **Ne pas sauter la refactorisation.** Sans elle, le code fonctionne mais devient un tas de rustines (c'est l'avertissement de Fowler).
- **Ne pas copier la sortie du programme dans l'attendu.** Si vous collez le résultat obtenu comme valeur attendue, le test ne vérifie plus rien.
- **Ne pas supprimer une assertion pour faire passer un test.** Corrigez le code ou la règle, pas la vérification.
- **Garder les tests unitaires petits au sens de Google.** Pas de réseau, pas de fichier, pas d'attente : ils doivent rester rapides.
- **Adapter la forme à votre projet.** Une application surtout faite de formulaires et d'accès à la base gagne souvent à avoir plus de tests d'intégration. Ce qui compte : des tests rapides, fiables, lisibles.
- **Le TDD n'est pas obligatoire partout.** Il brille sur les règles métier, moins sur la mise en page ou une exploration technique. Vous pouvez aussi l'utiliser seulement pour corriger un bug : écrire d'abord le test qui le reproduit.

## En entretien

- **« Que représente la pyramide des tests ? »** « Qu'il faut beaucoup de tests rapides et ciblés à la base, moins de tests d'intégration, et peu de tests de bout en bout, car ces derniers sont lents et fragiles. Je l'utilise comme repère, pas comme règle : je commence toujours par demander ce que l'équipe appelle un test unitaire. »
- **« Expliquez le TDD. »** « C'est un cycle court : j'écris un test qui échoue, j'écris le minimum de code pour le faire passer, puis je refactorise avec le filet de sécurité des tests. Je travaille un scénario à la fois. »
- **« Le TDD ralentit-il le développement ? »** « Au début, on écrit plus. Mais on passe moins de temps à déboguer et on modifie le code sans crainte. Je l'applique surtout sur la logique métier. » Restez honnête : si vous ne l'avez pratiqué qu'en projet d'école, dites-le et expliquez ce que vous en avez retenu.

## Mini-exercice

En 15 minutes, en TDD strict (un test rouge, puis le code, puis la refactorisation), ajoutez à `slugifier` une **longueur maximale** de 40 caractères, sans couper au milieu d'un mot.

1. Écrivez la liste des scénarios (titre court, titre trop long, coupure exactement sur un tiret).
2. Pour chacun, constatez le rouge avant d'écrire le code.
3. À la fin, relancez `npm test` : le test d'intégration passe-t-il toujours ? Pourquoi est-ce rassurant ?

## Sources

- [Martin Fowler, Test Pyramid (2012, révisé 2016 et 2017)](https://martinfowler.com/bliki/TestPyramid.html)
- [Martin Fowler, On the Diverse And Fantastical Shapes of Testing (2021)](https://martinfowler.com/articles/2021-test-shapes.html)
- [Martin Fowler, Test Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- [Kent Beck, Canon TDD](https://tidyfirst.substack.com/p/canon-tdd)
- [Simon Stewart, Test Sizes, Google Testing Blog (2010)](https://testing.googleblog.com/2010/12/test-sizes.html)
- [Kent C. Dodds, The Testing Trophy and Testing Classifications (2021)](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications)
- [Vitest, guide de démarrage](https://vitest.dev/guide/)
