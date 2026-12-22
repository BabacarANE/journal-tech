---
title: Git en équipe, branches courtes et pull requests qui se relisent vite
date: 2026-12-22
track: bonnes-pratiques
topic: git-workflow-branches-et-pull-requests
level: intermédiaire
reading: 9
summary: Comment travailler à plusieurs sur un même dépôt sans se marcher dessus : une branche par sujet, une pull request petite et claire, une fusion choisie en connaissance de cause, et les protections qui gardent la branche principale saine. Commandes testées avec Git 2.43.0.
---

## Pourquoi c'est important

Seul sur un projet de cours, on peut commiter directement sur `main` sans conséquence. En alternance, vous travaillerez dans un dépôt partagé par plusieurs personnes, avec un site ou une application en production qui dépend de la branche principale. Si chacun y pousse ses modifications quand il veut, on obtient des conflits permanents, des régressions que personne ne sait attribuer et des déploiements que l'on n'ose plus lancer.

Un **workflow Git** est l'ensemble des règles que l'équipe se donne pour répondre à trois questions : où écrit-on son code, comment le fait-on relire, et comment l'intègre-t-on ? Ce n'est pas une fonctionnalité de Git, c'est une convention d'équipe. Les recruteurs la testent souvent en entretien, parce qu'elle révèle si vous avez déjà travaillé en équipe.

Cette leçon prolonge celle sur [l'intégration continue avec GitHub Actions](../2026-12-09-integration-continue-github-actions/) : les contrôles automatiques n'ont de valeur que s'ils se déclenchent à chaque proposition de changement, et c'est exactement le rôle de la pull request.

## Comment ça marche

### Les briques

Une **branche** est un simple pointeur mobile vers un commit : en créer une ne copie rien et coûte presque rien. Une **pull request** (PR) est une fonctionnalité de GitHub (GitLab parle de *merge request*) qui propose de fusionner une branche dans une autre et ouvre la discussion avant la fusion. Elle se compose de plusieurs onglets : *Conversation* (description et échanges), *Commits*, *Checks* (tests et validations automatiques) et *Files changed* (le diff que relisent les reviewers).

Une PR peut aussi être ouverte en **brouillon** (*draft*) : elle ne peut pas être fusionnée et ne sollicite pas automatiquement les relecteurs désignés par le fichier des propriétaires de code. Cela permet de montrer un travail en cours et de demander un avis précoce.

### Le cycle d'une modification

```text
main        o---o---o-----------------o   (squash ou merge)
                     \               /
feat/recherche        o---o---o-----o     (courte durée de vie)
                      |
                      +-- PR : relecture + tests automatiques
```

1. On part d'un `main` à jour et on crée une **branche par sujet** (`feat/…`, `fix/…`).
2. On fait de petits commits cohérents, puis on pousse la branche.
3. On ouvre une PR : les tests automatiques se lancent, des collègues relisent.
4. On corrige selon les retours, puis on fusionne et on supprime la branche.

La documentation de Git elle-même (page `gitworkflows`) recommande une branche par sujet et des commits qui forment de petites étapes logiques : chacun doit rester cohérent et passer les tests, ce qui facilite la relecture, `git blame` et `git bisect` (la recherche automatique du commit qui a introduit un bug).

### Quelle stratégie de branches ?

| Stratégie | Principe | Quand l'envisager |
|---|---|---|
| Développement sur tronc (*trunk-based*) | Branches très courtes fusionnées sur `main` au moins une fois par jour, code inachevé masqué par des **feature flags** (interrupteurs de fonctionnalité) | Équipe qui livre en continu, bonne couverture de tests |
| Branches de fonctionnalité courtes + PR | Une branche par sujet, relue puis fusionnée en quelques jours | Cas le plus courant en équipe |
| Gitflow | Plusieurs branches principales et des branches de fonctionnalité longues | Logiciel livré par versions, plusieurs versions maintenues |

Atlassian résume le compromis : avec des branches longues, on s'expose davantage aux conflits et à la complexité, alors que le développement sur tronc s'appuie sur une branche principale toujours prête à être déployée. Retenez la règle de fond : **plus une branche vit longtemps, plus la fusion fait mal**.

## Mise en place pas à pas

Les commandes ci-dessous ont été exécutées avec **Git 2.43.0**. On ajoute une recherche à une API d'offres d'alternance.

### Étape 1 : créer sa branche

```bash
git switch main
git pull --rebase origin main
git switch -c feat/recherche-offres
```

`git switch -c` crée la branche et s'y place en une seule opération, à partir de la position actuelle.

### Étape 2 : des commits lisibles

```bash
git add recherche.js
git commit -m "feat(offres): ajoute la recherche par mot-clé"
git commit -am "fix(offres): ignore la casse"
git push -u origin feat/recherche-offres
```

Le format `type(portée): description` vient de la spécification **Conventional Commits 1.0.0**. `feat` signale une nouvelle fonctionnalité, `fix` une correction ; d'autres types (`docs`, `refactor`, `test`, `build`, `chore`) sont admis. Un point d'exclamation avant les deux-points, ou un pied de message `BREAKING CHANGE:`, annonce un changement incompatible. Avantage : des outils peuvent en déduire le numéro de version suivant et produire un journal des modifications.

### Étape 3 : ouvrir la pull request

Sur GitHub, ouvrez la PR (en brouillon si le travail n'est pas terminé). Une bonne description tient en cinq lignes :

```markdown
## Objet
Permet de rechercher une offre par mot-clé, sans tenir compte de la casse.

## Comment tester
`GET /offres?q=data` renvoie les offres dont le titre contient « data ».

Closes #42
```

Les mots `close`, `closes`, `fix`, `fixes`, `resolve`, `resolves` (et leurs formes au passé) suivis de `#numéro` ferment automatiquement l'issue liée lors de la fusion. Condition à connaître : la PR doit viser la **branche par défaut** du dépôt, sinon le mot-clé est ignoré.

### Étape 4 : suivre l'évolution de `main`

Pendant la relecture, `main` a avancé. On remet sa branche à jour en **rejouant** ses commits par-dessus la nouvelle base :

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease origin feat/recherche-offres
```

Le `rebase` réécrit les commits : leurs identifiants changent, donc un `git push` simple est refusé (l'erreur affichée est `non-fast-forward`). Il faut forcer, mais avec `--force-with-lease` plutôt que `--force` : le push n'écrase la branche distante que si elle est dans l'état que vous attendiez. Si un collègue y a poussé entre-temps, Git refuse au lieu de détruire son travail. En cas de conflit pendant le rebase, corrigez les fichiers, puis `git add` et `git rebase --continue` (ou `git rebase --abort` pour revenir en arrière).

Règle de prudence reprise de la documentation Git : une fois une branche fusionnée ailleurs, ne la rebasez plus. Et ne réécrivez que vos propres branches de travail.

### Étape 5 : choisir comment fusionner

GitHub propose trois méthodes :

| Méthode | Effet sur l'historique | À savoir |
|---|---|---|
| Merge commit (par défaut) | Tous les commits sont conservés, plus un commit de fusion | Garde les identifiants d'origine, historique en graphe |
| Squash and merge | Les commits de la PR deviennent un seul commit | Historique net, mais on perd le détail des commits et des auteurs intermédiaires |
| Rebase and merge | Chaque commit est rejoué sur `main`, sans commit de fusion | Historique linéaire, mais GitHub réécrit les commits (nouveaux identifiants, signatures perdues) |

Le squash donne un commit par PR : c'est pratique avec des messages de type Conventional Commits, puisque le titre de la PR devient le message. Aucune méthode n'est universelle : demandez ce que l'équipe a choisi, et respectez-le.

### Étape 6 : nettoyer

```bash
git switch main
git pull origin main
git branch -d feat/recherche-offres
git fetch --prune
```

Après un squash, Git ne retrouve pas vos commits d'origine dans `main` : `git branch -d` peut répondre « not fully merged ». Si la PR est bien fusionnée, `git branch -D` supprime la branche locale. `git fetch --prune` retire les références vers les branches distantes supprimées.

## Bonnes pratiques et pièges courants

- **Une PR, un sujet.** Une PR de 5 000 lignes est relue en diagonale ; une PR de 150 lignes, réellement.
- **Commitez petit et souvent** : il est plus facile de regrouper des commits que de découper un gros commit.
- **Protégez `main`.** GitHub permet d'exiger un nombre d'approbations avant fusion, des contrôles automatiques réussis (avec ou non l'obligation d'être à jour avec la base), la résolution des commentaires, un historique linéaire, ou de bloquer les poussées forcées et les suppressions (bloquées par défaut). Les *rulesets* sont une alternative plus récente aux règles de protection classiques : plusieurs peuvent s'appliquer à la même branche. Un administrateur peut contourner ces règles, sauf si l'option « ne pas autoriser le contournement » est activée.
- **N'utilisez jamais `--force` nu** sur une branche partagée.
- **Ne laissez pas dormir une branche.** Au-delà de quelques jours, découpez le travail ou cachez-le derrière un feature flag.
- **Ne commitez pas de secrets** (clés, mots de passe) : même supprimés dans un commit suivant, ils restent dans l'historique.
- **Relisez votre propre diff** avant de demander une revue : vous trouverez seul la moitié des remarques.

## En entretien

- « Comment travaillez-vous avec Git en équipe ? » : « Je crée une branche courte par sujet à partir de `main`, je fais des commits petits avec des messages normalisés, j'ouvre une pull request que les tests automatiques valident et qu'un collègue relit, puis je fusionne et je supprime la branche. »
- « Rebase ou merge ? » : « Le rebase garde un historique linéaire mais réécrit les commits : je ne l'utilise que sur mes branches non partagées, avec `--force-with-lease`. Le merge conserve l'historique tel quel. Je m'adapte à la convention du dépôt. »
- « Comment éviter les conflits ? » : « Des branches de courte durée, des PR petites, et une synchronisation régulière avec `main`. »

## Mini-exercice

Quinze minutes, sur un dépôt de test (un dépôt GitHub personnel convient) :

1. Créez une branche `feat/readme-installation` et ajoutez une section « Installation » à votre `README.md` en deux commits au format Conventional Commits.
2. Poussez-la et ouvrez une PR en brouillon avec une description de trois rubriques, puis passez-la en « prête pour relecture ».
3. Sur `main`, ajoutez un commit sur une autre ligne du `README.md`, puis synchronisez votre branche avec `git rebase origin/main` et `git push --force-with-lease`.
4. Fusionnez avec « Squash and merge », puis supprimez la branche en local et sur le serveur.
5. Bonus : activez une protection de branche exigeant une PR sur `main` et constatez que le push direct est refusé.

## Sources

- [Git, gitworkflows (documentation officielle)](https://git-scm.com/docs/gitworkflows.html)
- [Git, git-switch](https://git-scm.com/docs/git-switch)
- [Git, git-push (option --force-with-lease)](https://git-scm.com/docs/git-push)
- [GitHub Docs, À propos des pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs, Méthodes de fusion](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)
- [GitHub Docs, Branches protégées](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Docs, Lier une pull request à une issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [Atlassian, Trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)
