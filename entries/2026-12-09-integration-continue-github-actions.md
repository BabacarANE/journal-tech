---
title: Intégration continue avec GitHub Actions, de zéro à un workflow fiable
date: 2026-12-09
track: devops
topic: integration-continue-github-actions
level: débutant
reading: 9
summary: À chaque push ou pull request, un robot installe le projet, lance les tests et dit si tout va bien. On construit un premier workflow GitHub Actions pour un projet Node.js, avec cache, matrice de versions et permissions minimales, puis on voit les pièges de sécurité à éviter.
---

## Pourquoi c'est important

Imaginez une équipe de quatre personnes qui fusionne ses modifications dans la branche principale. Sans automatisation, chacun lance (ou oublie de lancer) les tests sur sa machine, avec sa version de Node.js et ses fichiers locaux. Résultat classique : « chez moi ça marche », puis un bug découvert trois jours plus tard, quand plus personne ne sait quel commit l'a introduit.

L'**intégration continue** (CI, pour *Continuous Integration*) est la pratique qui règle ce problème : à chaque modification poussée sur le dépôt, un serveur neutre refait le même parcours, toujours dans un environnement propre et identique : récupérer le code, installer les dépendances, vérifier le style, lancer les tests, construire l'application. Si une étape échoue, l'équipe le voit tout de suite, sur la pull request concernée, avant la fusion.

**GitHub Actions** est le service d'automatisation intégré à GitHub. Il sert à la CI, mais aussi à bien d'autres tâches : publier un site (c'est exactement ce qui déploie ce journal à chaque push), construire une image Docker, relancer des tâches la nuit. Pour une alternance, c'est l'outil de CI que vous croiserez le plus souvent, parce qu'il suffit d'avoir un dépôt GitHub pour l'utiliser.

## Comment ça marche

### Le vocabulaire

Un **workflow** est un fichier YAML (format texte à base d'indentation) placé dans le dossier `.github/workflows` du dépôt, avec l'extension `.yml` ou `.yaml`. Il se compose de quelques briques :

```
workflow (un fichier YAML)
 ├── on : les événements déclencheurs (push, pull_request, planning...)
 └── jobs : des groupes d'étapes
      ├── job "test"  -> tourne sur un runner (une machine virtuelle)
      │    ├── step 1 : uses (réutiliser une action existante)
      │    ├── step 2 : run  (exécuter une commande shell)
      │    └── step 3 : run
      └── job "build" -> needs: test (attend la réussite de "test")
```

- Un **événement** (`on`) déclenche le workflow. Les plus courants : `push`, `pull_request`, `workflow_dispatch` (lancement manuel depuis l'interface) et `schedule` (planification de type cron, en UTC par défaut).
- Un **job** est un ensemble d'étapes exécutées sur un même **runner**, la machine fournie par GitHub (`ubuntu-latest` par exemple). Par défaut, les jobs d'un workflow tournent en parallèle ; la clé `needs` permet d'imposer un ordre : si le job dont on dépend échoue, les jobs suivants sont ignorés.
- Une **étape** (`step`) est soit une commande (`run`), soit l'appel d'une **action** (`uses`), une brique réutilisable écrite par GitHub, la communauté ou vous-même. La référence s'écrit `propriétaire/dépôt@version`.

Chaque job démarre sur une machine vierge : rien n'est conservé d'un run à l'autre, sauf ce que vous mettez explicitement en cache ou en artefact. C'est ce qui garantit la reproductibilité, et c'est aussi pourquoi la première étape est presque toujours de récupérer le code.

## Mise en place pas à pas

On prend un projet Node.js qui possède un `package-lock.json` et des scripts `lint` et `test` dans son `package.json`. Versions utilisées dans cette leçon : `actions/checkout@v7` et `actions/setup-node@v7`, les versions majeures les plus récentes au moment de la rédaction d'après les dépôts officiels de ces actions (certaines pages de la documentation GitHub affichent encore des exemples avec des versions plus anciennes : vérifiez toujours la page de l'action elle-même).

Créez le fichier `.github/workflows/ci.yml` :

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    strategy:
      matrix:
        node-version: [22, 24]
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npm test
```

Commitez, poussez, puis ouvrez l'onglet **Actions** du dépôt : le run apparaît, avec un job par version de Node.js, et chaque étape se déplie pour afficher ses journaux.

Reprenons les choix un par un.

**Les déclencheurs.** Le workflow se lance sur chaque push vers `main` et sur chaque pull request. Les pull requests sont le cas le plus important : le résultat s'affiche directement sur la page de la PR.

**`permissions: contents: read`.** Chaque run reçoit un jeton temporaire, le `GITHUB_TOKEN`, qui permet au workflow d'agir sur le dépôt. La documentation de sécurité recommande de le limiter au strict nécessaire, car un jeton aux droits réduits limite les dégâts s'il fuit. Détail utile : dès qu'on déclare un droit explicitement, tous ceux qu'on ne cite pas passent à `none`. Ici, la CI ne fait que lire le code, donc `contents: read` suffit.

**`concurrency`.** Si vous poussez trois commits en deux minutes, inutile de laisser tourner les deux premiers runs. Les runs d'un même groupe (ici : une branche donnée) s'excluent, et `cancel-in-progress: true` annule celui qui est en cours quand un plus récent arrive. Attention : c'est bien pour des tests, mais pas pour un déploiement, qu'on ne veut pas interrompre à mi-chemin. Le workflow qui publie ce journal utilise d'ailleurs `cancel-in-progress: false`.

**`timeout-minutes`.** Sans cette clé, la durée maximale d'un job est de 360 minutes. Un test qui boucle à l'infini vous consommerait six heures de calcul. Une limite à 10 minutes est une bonne habitude.

**`strategy.matrix`.** La matrice crée un job par combinaison de valeurs : ici deux jobs, un avec Node.js 22 et un avec Node.js 24. On vérifie ainsi que le projet fonctionne sur plusieurs versions. Une matrice peut produire jusqu'à 256 jobs par run. Par défaut, `fail-fast` vaut `true` : si une combinaison échoue, GitHub annule les autres jobs de la matrice encore en cours. C'est économique, mais si vous voulez voir *toutes* les combinaisons en échec, passez-le à `false`.

**`cache: npm`.** L'action `setup-node` peut mettre en cache les paquets téléchargés par npm. La clé de cache est calculée à partir du fichier de verrouillage (`package-lock.json`), donc le cache se renouvelle quand vos dépendances changent. Précision importante : ce qui est mis en cache, ce sont les données globales de npm, pas votre dossier `node_modules`.

**`npm ci` plutôt que `npm install`.** `npm ci` installe exactement les versions décrites dans `package-lock.json` sans modifier ce fichier, et il est généralement plus rapide, d'après la documentation de GitHub. En CI, on veut une installation reproductible, pas une installation qui « met à jour au passage ».

## Bonnes pratiques et pièges courants

**1. Rendre la CI obligatoire.** Une CI que personne n'est forcé de respecter finit ignorée. Dans les règles de protection de branche, l'option « Require status checks to pass before merging » exige que les vérifications choisies aient un statut réussi, ignoré ou neutre avant de pouvoir fusionner. Un détail piégeux relevé par la documentation : si vous exigez des vérifications précises, les noms de jobs doivent être uniques entre tous les workflows, sinon les résultats deviennent ambigus et peuvent bloquer des pull requests.

**2. Ne jamais injecter une donnée non fiable directement dans un script.** Une expression comme `${{ github.event.pull_request.title }}` est remplacée par son texte *avant* l'exécution du script shell. Si un contributeur met du code shell dans le titre de sa PR, ce code peut s'exécuter dans votre job. La parade recommandée par la documentation : passer la valeur par une variable d'environnement intermédiaire, puis la lire comme une variable shell.

```yaml
      - name: Afficher le titre de la PR
        env:
          TITLE: ${{ github.event.pull_request.title }}
        run: echo "Titre : $TITLE"
```

**3. Épingler les actions tierces.** Une référence comme `@v7` pointe vers une étiquette (tag) que son auteur peut déplacer. Pour les actions de tiers peu connus, la documentation recommande de fixer un **SHA de commit complet**, en vérifiant qu'il provient du dépôt principal de l'action et non d'un fork. Pour garder ces références à jour sans effort, Dependabot sait proposer des mises à jour des actions utilisées dans vos workflows.

**4. Se méfier de `pull_request_target` et `workflow_run`.** Contrairement à `pull_request` (dont les runs venant de forks reçoivent un jeton en lecture seule et aucun secret), ces déclencheurs peuvent avoir accès aux secrets. Les combiner avec le checkout du code d'une PR non fiable peut mener à la prise de contrôle du dépôt. D'ailleurs, la version 7 de `actions/checkout` a justement ajouté un blocage du checkout des PR de forks pour ces deux déclencheurs.

**5. Gérer les secrets proprement.** Pas de valeur sensible en clair dans un fichier de workflow : on utilise les secrets du dépôt. Évitez de ranger du JSON ou du YAML entier dans un seul secret : le masquage dans les journaux repose sur des correspondances exactes, il vaut mieux un secret par valeur. Si un secret apparaît dans un journal, on le supprime et on le renouvelle.

**6. Éviter les runners auto-hébergés sur un dépôt public.** N'importe qui peut ouvrir une pull request ; la documentation de sécurité déconseille presque toujours d'y exposer sa propre machine. (Et si vous en utilisez un, l'action `setup-node` récente demande une version de l'agent de runner suffisamment récente.)

**7. Garder un workflow rapide.** Une CI qui dure vingt minutes est contournée. Cache des dépendances, `timeout-minutes`, annulation des runs obsolètes, jobs en parallèle : ce sont les leviers de base.

## En entretien

- **« C'est quoi la CI ? »** « C'est la pratique qui consiste à vérifier automatiquement chaque modification : un serveur propre récupère le code, installe les dépendances, lance les tests et bloque la fusion si ça échoue. Ça évite le "chez moi ça marche" et ça détecte les régressions tout de suite. »
- **« Comment avez-vous mis en place la CI sur un projet ? »** « J'ai créé un workflow GitHub Actions déclenché sur les pull requests, avec `npm ci`, le lint et les tests, une matrice sur deux versions de Node.js, le cache des dépendances et des permissions réduites à `contents: read`. J'ai ensuite rendu le job obligatoire dans la protection de branche. »
- **« Quels risques de sécurité connaissez-vous avec GitHub Actions ? »** « L'injection de script quand on interpole une donnée non fiable dans un `run`, les actions tierces non épinglées, un `GITHUB_TOKEN` trop permissif, et les déclencheurs privilégiés comme `pull_request_target` combinés à du code de fork. »

## Mini-exercice (15 minutes)

1. Prenez un petit projet à vous (Node.js, ou adaptez avec `actions/setup-python` ou `actions/setup-java` pour Django ou Spring Boot) et créez `.github/workflows/ci.yml` d'après l'exemple.
2. Poussez sur une branche et ouvrez une pull request : observez le run dans l'onglet Actions.
3. Cassez volontairement un test, poussez, et constatez que le job passe en rouge sur la PR. Corrigez.
4. Bonus : ajoutez `fail-fast: false` sous `strategy`, puis ajoutez une troisième version dans la matrice et regardez combien de jobs sont créés.

## Sources

- [Syntaxe des workflows GitHub Actions (docs officielles)](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Construire et tester du code Node.js avec GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs)
- [Utilisation sécurisée de GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
- [Branches protégées et vérifications d'état obligatoires](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Action actions/setup-node (README)](https://github.com/actions/setup-node)
- [Action actions/checkout (journal des modifications)](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
