---
title: Django : l'ORM et les migrations, faire évoluer sa base sans la casser
date: 2026-12-28
track: frameworks
topic: django-orm-migrations
level: intermédiaire
reading: 10
summary: Comment Django traduit vos classes Python en tables et en requêtes SQL, et comment les migrations font évoluer le schéma d'une base qui contient déjà des données. Au programme : QuerySets paresseux, problème N+1 (avec les nouveaux modes de chargement de Django 6.1) et une migration de données complète, testée de bout en bout.
---

## Pourquoi c'est important

Dans la leçon du 21 décembre, vous avez vu le chemin d'une requête dans Django. Il reste la moitié du travail quotidien d'un développeur web : stocker des données, les lire efficacement, et surtout **changer la structure de la base alors que l'application tourne et que des données existent déjà**.

Deux notions répondent à ces besoins :

- l'**ORM** (Object-Relational Mapping, « mapping objet-relationnel ») : la couche qui fait correspondre une classe Python à une table et une instance à une ligne, et qui construit le SQL à votre place ;
- les **migrations** : des fichiers Python, versionnés avec le code, qui décrivent pas à pas l'évolution du schéma de la base.

Côté Java, l'équivalent de l'ORM est JPA/Hibernate (vu avec Spring Data JPA). Pour le schéma, la différence de philosophie est notable : avec des outils comme Flyway ou Liquibase, vous écrivez le plus souvent vous-même les scripts de changement. Django, lui, **génère** la migration en comparant vos modèles à l'état précédent, puis vous la relisez et l'ajustez. En entretien, savoir expliquer ce cycle est un vrai plus.

## Comment ça marche

### L'ORM et les QuerySets paresseux

Une requête Django s'écrit en enchaînant des méthodes sur un **QuerySet** (un objet qui représente une requête, pas son résultat). Le point clé : un QuerySet est **paresseux**. Construire ou enchaîner des `filter()` et `exclude()` ne touche pas la base ; le SQL part seulement à l'**évaluation** : boucle `for`, `list()`, test de véracité, ou affichage du QuerySet entier. Chaque méthode renvoie un nouveau QuerySet, l'ancien reste intact.

Les filtres utilisent la syntaxe `champ__operateur=valeur` (`titre__icontains`, `publie_le__gte`) et peuvent traverser les relations (`auteur__nom="Victor Hugo"`). Pour comparer deux colonnes ou faire un calcul côté base, on utilise `F()` ; pour un « OU » ou un « NON », des objets `Q`.

### Les migrations : un historique, pas une photo

Le schéma n'est pas décrit par un seul fichier mais par une **suite ordonnée de migrations** dans le dossier `migrations/` de chaque application. Chaque fichier contient :

- `dependencies` : les migrations qui doivent passer avant (c'est un graphe, pas juste un numéro) ;
- `operations` : une liste d'opérations déclaratives (`CreateModel`, `AddField`, `RemoveField`, `RunPython`...).

Django retient celles déjà appliquées dans une table de la base nommée `django_migrations`. La commande `migrate` calcule la différence entre ce que contient le dossier et ce que la table a enregistré, puis exécute le reste.

```
models.py ──makemigrations──► 0002_xxx.py ──migrate──► base de données
 (vérité                       (à relire et              (+ une ligne dans
  souhaitée)                    à versionner)             django_migrations)
```

## Mise en place pas à pas

Versions utilisées : **Django 6.1.4** (dernière version stable indiquée sur le site officiel au moment de la rédaction ; la 6.1 est sortie le 5 août 2026 et fonctionne avec Python 3.12 à 3.15) et SQLite, la base par défaut. La version 5.2 LTS reçoit des correctifs de sécurité jusqu'en avril 2028. Tout ce qui suit a été exécuté pour de vrai avec Django 6.1.4.

### Étape 1 : un premier modèle

Dans une app `catalogue` (déclarée dans `INSTALLED_APPS`) :

```python
from django.db import models


class Livre(models.Model):
    titre = models.CharField(max_length=200)
    auteur_nom = models.CharField(max_length=100)
    publie_le = models.DateField()

    def __str__(self):
        return self.titre
```

```bash
python manage.py makemigrations catalogue
python manage.py sqlmigrate catalogue 0001
python manage.py migrate
python manage.py showmigrations catalogue
```

`makemigrations` écrit `catalogue/migrations/0001_initial.py` et annonce `+ Create model Livre`. `sqlmigrate` affiche le SQL **sans l'exécuter** (ici un `CREATE TABLE "catalogue_livre"...`) : c'est la bonne habitude avant de toucher une base de production. `showmigrations` marque d'un `[X]` les migrations appliquées.

Ajoutez trois livres dans `python manage.py shell` avec `Livre.objects.create(titre=..., auteur_nom=..., publie_le=...)`, dont deux du même auteur.

### Étape 2 : changer le schéma (le cas réaliste)

Le texte libre pour l'auteur pose problème : fautes de frappe, doublons. On veut une vraie table `Auteur` liée par clé étrangère. Faire cela en une seule fois est risqué : on procède en trois migrations, une approche souvent appelée « élargir, migrer, contracter ».

**Élargir** : on ajoute la nouvelle structure en gardant l'ancienne.

```python
class Auteur(models.Model):
    nom = models.CharField(max_length=100, unique=True)

    def __str__(self):
        return self.nom


class Livre(models.Model):
    titre = models.CharField(max_length=200)
    auteur_nom = models.CharField(max_length=100)
    auteur = models.ForeignKey(
        Auteur, null=True, on_delete=models.PROTECT, related_name="livres"
    )
    publie_le = models.DateField()
```

```bash
python manage.py makemigrations catalogue --name auteur_table
```

Django annonce `+ Create model Auteur` et `+ Add field auteur to livre`. Remarquez `null=True` : les livres existants n'ont pas encore d'auteur, la colonne doit donc accepter le vide. Sans cela, Django vous demanderait une valeur par défaut à appliquer à toutes les lignes.

**Migrer** : une migration de données, que Django ne peut pas deviner. On crée un fichier vide, puis on le remplit.

```bash
python manage.py makemigrations catalogue --empty --name copier_auteurs
```

```python
from django.db import migrations


def copier_vers_auteur(apps, schema_editor):
    Livre = apps.get_model("catalogue", "Livre")
    Auteur = apps.get_model("catalogue", "Auteur")
    for livre in Livre.objects.filter(auteur__isnull=True):
        auteur, _ = Auteur.objects.get_or_create(nom=livre.auteur_nom)
        livre.auteur = auteur
        livre.save(update_fields=["auteur"])


class Migration(migrations.Migration):
    dependencies = [
        ("catalogue", "0002_auteur_table"),
    ]

    operations = [
        migrations.RunPython(copier_vers_auteur, migrations.RunPython.noop),
    ]
```

Deux détails importants. D'abord `apps.get_model(...)` : on n'importe **pas** `Livre` depuis `models.py`, car ce modèle pourrait être plus récent que la migration. On utilise la version « historique » reconstruite à ce point précis de l'histoire (et elle ne possède pas vos méthodes personnalisées, comme un `save()` redéfini). Ensuite, le second argument de `RunPython` est l'opération inverse : `RunPython.noop` signifie « ne rien faire en retour arrière », ce qui rend la migration réversible. Sans second argument, l'annuler est impossible.

Après `python manage.py migrate`, une requête `Livre.objects.values_list("titre", "auteur__nom")` montre que chaque livre est rattaché à son auteur, et la table `Auteur` ne contient que deux lignes pour nos trois livres.

**Contracter** : une fois le code basculé, on supprime l'ancien champ. On retire la ligne `auteur_nom` de `models.py`, puis `makemigrations --name retirer_auteur_nom` (`- Remove field auteur_nom from livre`) et `migrate`.

## Bonnes pratiques et pièges courants

**Côté ORM**

- **Le problème N+1.** Parcourir 3 livres en lisant `livre.auteur.nom` à chaque tour a produit, dans mon essai, **4 requêtes** : une pour la liste, puis une par livre. Avec 1 000 livres, c'est 1 001 requêtes. Les remèdes classiques : `select_related("auteur")` (une jointure SQL, **1 requête** dans mon essai) ou `prefetch_related("auteur")` (une seconde requête groupée, **2 requêtes**).
- **Nouveauté de Django 6.1 : les modes de chargement.** `Livre.objects.fetch_mode(models.FETCH_PEERS)` charge à la demande le champ manquant pour toutes les instances issues du même QuerySet : le même parcours est tombé à **2 requêtes**, sans rien deviner à l'avance. Le mode `FETCH_RAISE` lève une exception `FieldFetchBlocked` à la première lecture non préchargée, pratique pour détecter les N+1 dans les parties critiques.
- **Mesurer avant d'optimiser.** `QuerySet.explain()` affiche le plan d'exécution, et `django.db.connection.queries` (ou l'outil `django-debug-toolbar`) permet de compter les requêtes. La documentation insiste aussi sur les index (`db_index=True` ou `Meta.indexes`) pour les colonnes souvent filtrées ou triées.
- **Réutiliser un QuerySet déjà évalué** plutôt que de refaire `count()`, `exists()` puis une boucle : chaque appel peut coûter une requête.
- **`update()` et `delete()` en masse** s'exécutent directement en SQL : ils n'appellent pas la méthode `save()` des instances et ne déclenchent pas les signaux.

**Côté migrations**

- **Versionner les migrations** avec le code, dans le même commit que le changement de modèle. Ne les modifiez pas après qu'elles ont été appliquées ailleurs : ajoutez-en une nouvelle.
- **Relire ce que `makemigrations` génère.** La documentation prévient que la détection n'est pas parfaite ; elle peut notamment mal interpréter un renommage et produire une suppression suivie d'un ajout, donc une perte de données.
- **Penser au retour arrière.** `migrate catalogue 0003` revient à l'état de la migration 0003, `migrate catalogue zero` annule tout, et `migrate --plan` montre d'abord ce qui va se passer. Attention : dans mon essai, annuler la suppression du champ `auteur_nom` a échoué avec une `IntegrityError` (colonne `NOT NULL` sans valeur à remettre dans des lignes existantes). Un retour arrière sur des données réelles n'est donc jamais garanti : sauvegardez avant.
- **Ajouter un champ obligatoire à une table remplie** : ajoutez-le d'abord nullable, remplissez-le (migration de données), puis rendez-le obligatoire.
- **Conflits entre branches.** Deux branches qui créent chacune une migration `0005` produisent deux « têtes » dans le graphe. Django le signale et propose de les fusionner (`makemigrations --merge`).
- **Intégration continue.** `python manage.py makemigrations --check` retourne un code d'erreur si un modèle a changé sans migration : une ligne utile dans votre pipeline.
- **Ne pas abuser de `--fake`** : cette option marque une migration comme appliquée sans l'exécuter. Elle est réservée aux cas avancés.
- **Anciennes migrations.** `squashmigrations` fusionne un long historique en moins de fichiers, quand le projet en accumule trop.

## En entretien

- **« À quoi servent les migrations ? »** « Elles décrivent l'évolution du schéma comme une suite de fichiers versionnés avec le code. Django les génère à partir des modèles, je les relis, puis `migrate` applique celles qui manquent, en s'appuyant sur une table qui mémorise l'historique. Tous les environnements, de mon poste à la production, suivent le même chemin. »
- **« Qu'est-ce que le problème N+1 et comment l'éviter ? »** « Une requête pour la liste, puis une de plus par élément pour lire une relation. Je le détecte en comptant les requêtes, et je le corrige avec `select_related` pour les clés étrangères, `prefetch_related` pour les relations multiples, ou avec les modes de chargement ajoutés en Django 6.1. »
- **« Comment changer un schéma sans perdre les données ? »** « En trois temps : j'ajoute la nouvelle structure en laissant l'ancienne, je copie les données avec une migration `RunPython` réversible, puis je supprime l'ancienne structure une fois le code basculé. »

## Mini-exercice (15 minutes)

1. Reproduisez le projet avec Django 6.1 et vos trois livres, puis menez les trois migrations de l'étape 2.
2. Avec `sqlmigrate catalogue 0002`, repérez la colonne ajoutée à la table `catalogue_livre` et l'index créé pour elle.
3. Dans `python manage.py shell`, comptez les requêtes d'une boucle `for l in Livre.objects.all(): l.auteur.nom` avec `CaptureQueriesContext` (module `django.test.utils`), puis comparez avec `select_related("auteur")` et `fetch_mode(models.FETCH_PEERS)`.
4. Bonus : annulez la migration 0003 puis relancez `migrate` pour vérifier que votre migration de données est bien réversible.

## Sources

- [Django 6.1 : documentation des migrations](https://docs.djangoproject.com/en/6.1/topics/migrations/)
- [Django 6.1 : écrire des requêtes (QuerySets)](https://docs.djangoproject.com/en/6.1/topics/db/queries/)
- [Django 6.1 : optimisation des accès à la base](https://docs.djangoproject.com/en/6.1/topics/db/optimization/)
- [Django 6.1 : modes de chargement (fetch modes)](https://docs.djangoproject.com/en/6.1/topics/db/fetch-modes/)
- [Django 6.1 : notes de version](https://docs.djangoproject.com/en/6.1/releases/6.1/)
- [Django 6.1 : opérations de migration (RunPython, AddField...)](https://docs.djangoproject.com/en/6.1/ref/migration-operations/)
- [Django : écrire des migrations (guide pratique)](https://docs.djangoproject.com/en/6.0/howto/writing-migrations/)
- [Django : commandes django-admin et manage.py](https://docs.djangoproject.com/en/6.0/ref/django-admin/)
- [Tutoriel Django, partie 2 : modèles et migrations](https://docs.djangoproject.com/en/6.0/intro/tutorial02/)
- [Téléchargement et versions de Django](https://www.djangoproject.com/download/)
