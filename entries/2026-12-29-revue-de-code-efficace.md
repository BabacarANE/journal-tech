---
title: Revue de code efficace, relire pour améliorer le code sans bloquer l'équipe
date: 2026-12-29
track: bonnes-pratiques
topic: revue-de-code-efficace
level: intermédiaire
reading: 9
summary: Ce qu'un relecteur doit regarder (et ce qu'il peut laisser aux outils), comment écrire des commentaires clairs et courtois, pourquoi une petite pull request se relit mieux, et comment répondre aux retours quand c'est votre code qui est relu.
---

## Pourquoi c'est important

Dans la leçon de la semaine dernière sur [Git en équipe et les pull requests](../2026-12-22-git-workflow-branches-et-pull-requests/), la relecture apparaissait comme une étape du cycle. Aujourd'hui, on regarde ce qui s'y passe vraiment. Une **revue de code** (*code review*) consiste à faire examiner une modification par au moins une autre personne avant de l'intégrer à la branche principale. Les bugs trouvés à ce moment coûtent bien moins cher qu'en production, mais ce n'est pas le seul bénéfice : la revue diffuse la connaissance du code dans l'équipe, aligne les habitudes et fait progresser les juniors comme les seniors.

Mal conduite, elle produit l'inverse : des PR qui dorment trois jours, des discussions sur les virgules, un auteur vexé et un relecteur qui tamponne « OK » sans avoir lu. En alternance, vous serez relu dès la première semaine, et vous relirez vite le code des autres. Savoir le faire proprement est une compétence très visible.

## Comment ça marche

### Le critère de décision

Le guide de revue publié par Google (*Engineering Practices*) pose un principe simple : le relecteur doit approuver une modification dès qu'elle **améliore nettement la santé globale du code**, même si elle n'est pas parfaite. Il n'existe pas de code parfait, seulement du code meilleur. Deux risques s'opposent : un relecteur trop sévère décourage les contributions, un relecteur trop laxiste laisse la qualité s'éroder par petites concessions.

### Quoi regarder

Le même guide dresse une liste de points d'attention. En voici une version adaptée, du plus important au plus accessoire :

| Question | Ce qu'on vérifie |
|---|---|
| Conception | Le changement a-t-il sa place ici ? S'intègre-t-il proprement au reste ? |
| Fonctionnement | Fait-il ce que l'auteur voulait ? Cas limites, concurrence, erreurs visibles à la lecture ? |
| Complexité | Est-ce plus compliqué que nécessaire ? Anticipe-t-on un besoin qui n'existe pas encore ? |
| Tests | Y a-t-il des tests adaptés ? Échoueraient-ils si le code cassait ? |
| Nommage et commentaires | Les noms sont-ils clairs ? Les commentaires expliquent-ils le *pourquoi* plutôt que le *quoi* ? |
| Style et cohérence | Le guide de style de l'équipe est-il respecté ? |
| Documentation | Si l'usage, le build ou le déploiement changent, la documentation suit-elle ? |

Deux conseils de méthode viennent du même guide. D'abord, commencez par une **vue d'ensemble** : la description est-elle claire, le changement a-t-il du sens ? Ensuite, ouvrez en premier le ou les fichiers qui concentrent la logique, pour signaler tout de suite un problème de conception, avant de perdre du temps sur les détails. Lire les tests avant le code aide aussi à comprendre l'intention.

Tout ce qui est mécanique (formatage, imports inutilisés, règles de lint, tests qui passent) doit être délégué à l'**intégration continue** et aux outils automatiques. Le temps humain est réservé à ce qu'une machine ne sait pas juger : la conception, la lisibilité, les cas limites.

### Une revue, c'est aussi un échange de temps

Google insiste sur la vitesse : l'objectif est la rapidité de l'équipe entière, pas celle d'un seul développeur. Le guide fixe comme repère qu'une réponse doit arriver au plus tard un jour ouvré après la demande. Ce qui compte est le temps de première réponse, pas la durée totale. Si vous êtes occupé, dites quand vous pourrez regarder ou proposez un autre relecteur plutôt que de laisser la PR sans nouvelles. Autre point souvent oublié : on peut approuver tout en laissant quelques remarques, si elles sont mineures ou facultatives, à condition de préciser lesquelles.

## Mise en place pas à pas

Cette leçon n'a pas de version logicielle à installer : les mécanismes décrits sont ceux de GitHub, et l'exemple de code ci-dessous est du Java simple, valable quelle que soit la version.

### Étape 1 : préparer une PR relisible

La qualité de la revue commence chez l'auteur. Le guide Google recommande des changements **petits** : un seul sujet, tests inclus, le système restant fonctionnel après la fusion. Il donne un ordre de grandeur (environ 100 lignes, c'est raisonnable, 1 000 lignes c'est généralement trop) tout en précisant que le nombre de fichiers compte aussi. Les raisons : une petite PR est relue plus vite et plus en profondeur, introduit moins de bugs et se défait plus facilement si besoin. Autre règle utile : séparer les **refactorings** (réorganiser sans changer le comportement) des changements fonctionnels.

Ensuite, soignez la description. La première ligne résume l'action à l'impératif et doit se comprendre seule ; le corps explique le problème et pourquoi cette solution a été choisie. « Fix bug » ne dit rien ; voici un exemple utile :

```text
Refuser les candidatures dont l'e-mail est déjà enregistré

Une même personne pouvait postuler deux fois à la même offre, ce qui
faussait les statistiques du tableau de bord. On vérifie maintenant
l'unicité avant l'insertion et on renvoie une erreur 409.

Limite : la vérification est faite côté application. Une contrainte
d'unicité en base viendra dans une PR séparée.
```

### Étape 2 : relire sur GitHub

Dans l'onglet **Files changed**, survolez une ligne pour ajouter un commentaire, ou sélectionnez plusieurs lignes. Vos commentaires restent invisibles pour l'auteur (état « pending ») jusqu'à ce que vous cliquiez sur **Review changes** puis **Submit review**. Vous choisissez alors entre trois décisions :

- **Comment** : retour général, sans prendre position ;
- **Approve** : la modification est prête à être fusionnée ;
- **Request changes** : des retours doivent être traités avant la fusion.

Vous pouvez aussi proposer une **suggestion de changement** : un bloc de code que l'auteur applique en un clic, pratique pour une faute de frappe ou une petite reformulation. Le bouton **Viewed** d'un fichier permet de suivre votre avancement dans une PR longue ; il se décoche si le fichier est modifié ensuite. Côté auteur, vous ne pouvez pas approuver votre propre PR. Un fichier **CODEOWNERS** permet de solliciter automatiquement les propriétaires du code touché, et des règles de protection de branche peuvent exiger un nombre d'approbations avant fusion.

### Étape 3 : écrire des commentaires qui font avancer

Voici un extrait à relire :

```java
public Candidature postuler(String email, long offreId) {
    List<Candidature> toutes = repo.findAll();
    for (Candidature c : toutes) {
        if (c.getEmail().equals(email) && c.getOffreId() == offreId) {
            throw new IllegalStateException("deja postule");
        }
    }
    return repo.save(new Candidature(email, offreId));
}
```

Un mauvais commentaire : « Ce code est nul. » Il juge l'auteur, n'explique rien et ne dit pas quoi faire. Le guide Google demande l'inverse : commenter le code et non la personne, expliquer le *pourquoi*, et laisser l'auteur trouver la solution plutôt que la lui dicter ligne à ligne. Une version utile :

```text
issue: ce `findAll()` charge toutes les candidatures en mémoire à chaque
appel. Avec quelques milliers de lignes, la requête va devenir lente.
Une requête ciblée (par e-mail et par offre) renverrait au plus une ligne.

nitpick (non-blocking): "deja postule" gagnerait à être un message complet,
avec l'identifiant de l'offre.

praise: la règle métier est isolée dans une seule méthode, c'est lisible.
```

Les préfixes viennent de la convention **Conventional Comments** : un format `label (décoration): sujet`, avec des labels comme `praise`, `nitpick`, `suggestion`, `issue`, `question` ou `thought`, et des décorations `blocking` ou `non-blocking`. L'intérêt est de lever l'ambiguïté : l'auteur sait tout de suite ce qui bloque la fusion et ce qui est facultatif. Google propose une idée voisine avec les préfixes « Nit: » (détail mineur) ou « Optional / Consider » (à votre appréciation). Pensez aussi à signaler ce qui est bien fait : c'est motivant et cela renforce les bonnes pratiques.

## Bonnes pratiques et pièges courants

**Côté relecteur**
- Ne bloquez pas une PR pour des goûts personnels. Pour le style, le guide de l'équipe fait foi ; pour la conception, appuyez-vous sur des principes techniques, pas sur des préférences. Les faits et les données l'emportent sur les opinions.
- Posez une question quand vous ne comprenez pas. Si le code est difficile à lire, c'est déjà un retour valable, et l'éclaircissement doit finir dans le code ou dans un commentaire, pas seulement dans l'outil de revue.
- Face à une PR énorme, demandez de la découper plutôt que de la survoler.
- Un « LGTM » (*looks good to me*, « me semble bon ») engage : ne l'écrivez pas sans avoir lu.

**Côté auteur**
- Relisez votre propre diff avant de demander la revue : vous trouverez des oublis.
- Répondez à chaque commentaire, même par « fait ». Si vous n'êtes pas d'accord, expliquez calmement vos raisons.
- Ne prenez pas une remarque sur le code pour un jugement sur vous.

**En cas de désaccord durable.** Le guide Google propose de chercher d'abord un accord, puis d'échanger de vive voix (en notant la conclusion dans la PR), et enfin de faire arbitrer par un responsable technique. Une PR ne doit pas rester en suspens faute d'accord.

**Piège fréquent : confier à l'humain le travail de la machine.** Si vos revues parlent surtout d'indentation, ajoutez un formateur et un linter dans le pipeline CI.

## En entretien

- **« Comment relisez-vous le code d'un collègue ? »** « Je lis d'abord la description pour comprendre l'intention, puis les fichiers qui portent la logique, en vérifiant la conception, les cas limites et les tests. Je laisse la forme aux outils automatiques et j'indique pour chaque remarque si elle est bloquante ou facultative. »
- **« Que faites-vous si vous n'êtes pas d'accord avec un relecteur ? »** « Je cherche d'abord à comprendre son argument. Si on n'avance pas, je propose d'en parler directement, puis de noter la décision dans la PR, et au besoin de demander l'avis du référent technique. »
- **« Qu'est-ce qu'une bonne PR ? »** « Une PR courte qui traite un seul sujet, avec ses tests et une description qui explique le pourquoi, pour qu'elle soit relue vite et sérieusement. »

## Mini-exercice

Quinze minutes, sur un de vos dépôts de cours ou de projet :

1. Ouvrez une ancienne PR (ou créez-en une sur une branche de test) et relisez-la comme si ce n'était pas la vôtre, sur l'onglet **Files changed**.
2. Rédigez quatre commentaires avec des préfixes différents : un `issue`, un `suggestion`, un `nitpick (non-blocking)` et un `praise`. Pour l'un d'eux, utilisez le bouton de suggestion de changement.
3. Réécrivez la description de la PR avec une première ligne à l'impératif et un corps de trois phrases qui expliquent le problème, la solution et une limite.
4. Notez ce qu'un linter ou la CI aurait pu vérifier à votre place.

## Sources

- Google, *Engineering Practices*, [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
- Google, *Engineering Practices*, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- Google, *Engineering Practices*, [Navigating a CL in review](https://google.github.io/eng-practices/review/reviewer/navigate.html)
- Google, *Engineering Practices*, [Speed of Code Reviews](https://google.github.io/eng-practices/review/reviewer/speed.html)
- Google, *Engineering Practices*, [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html)
- Google, *Engineering Practices*, [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- Google, *Engineering Practices*, [Writing good CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html)
- GitHub Docs, [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- GitHub Docs, [Pull request reviews](https://docs.github.com/en/pull-requests/reference/pull-request-reviews)
- [Conventional Comments](https://conventionalcomments.org/)
