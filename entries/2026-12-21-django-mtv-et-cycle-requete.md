---
title: Django : le modèle MTV et le voyage d'une requête
date: 2026-12-21
track: frameworks
topic: django-mtv-et-cycle-requete
level: débutant
reading: 9
summary: Django se présente comme un framework MTV (modèle, template, vue) et non MVC. Suivez une requête de l'URL jusqu'à la page HTML, puis créez un petit catalogue de livres pour voir chaque pièce en action.
---

## Pourquoi c'est important

Depuis des semaines, ce journal parle de Spring Boot : contrôleurs, injection de dépendances, JPA, sécurité. Django est l'autre grand framework web « tout compris » de votre stack, côté Python. Il est très demandé pour les offres d'alternance en développement fullstack et en data (beaucoup d'outils de données sont écrits en Python), et on vous demandera tôt ou tard « quelle différence avec Spring ? ».

Un **framework web** est un squelette de code qui gère les tâches répétitives (recevoir une requête HTTP, choisir le bon code à exécuter, parler à la base de données, produire une réponse) pour que vous n'écriviez que la logique propre à votre application. Django est dit « batteries included » : l'accès à la base (ORM), l'administration, l'authentification, les formulaires et les sessions sont fournis d'origine.

Pour être à l'aise avec Django, il faut deux choses : savoir ce que veulent dire ses trois lettres, **MTV**, et savoir ce qui se passe entre le moment où le navigateur envoie une requête et celui où il reçoit une page. C'est l'objet de cette leçon.

## Comment ça marche

### MTV : Modèle, Template, Vue

Vous connaissez peut-être **MVC** (Modèle, Vue, Contrôleur), où le contrôleur reçoit la requête, interroge le modèle et choisit la vue. Django découpe pareillement mais nomme les pièces autrement. La FAQ officielle explique ce choix : pour Django, la **vue** décrit *quelles données* on présente, et le **template** décrit *comment* on les présente. Le rôle de contrôleur est tenu, selon la FAQ, par le framework lui-même : la mécanique qui envoie chaque requête vers la bonne vue d'après la configuration des URL.

| Django (MTV) | Rôle | Équivalent approximatif en Spring MVC |
|---|---|---|
| **Modèle** (`models.py`) | Décrit les données et leur table en base | Entité JPA |
| **Template** (fichier `.html`) | Décrit l'affichage, avec un petit langage de gabarit | Modèle Thymeleaf |
| **Vue** (fonction ou classe Python) | Reçoit la requête, récupère les données, renvoie une réponse | Méthode de contrôleur |
| **URLconf** (`urls.py`) | Associe une URL à une vue | Annotations `@GetMapping` et dispatcher |

Attention au piège de vocabulaire : une « vue » Django ressemble à ce que vous appelez « contrôleur » ailleurs. En entretien, retenez cette phrase : *la vue Django est du code, pas du HTML*.

### Le voyage d'une requête

Voici ce qui se passe quand un navigateur demande `/livres/3/` :

```
Navigateur
   │  requête HTTP
   ▼
Serveur (WSGI ou ASGI) ──► Django construit un objet HttpRequest
   │
   ▼
Middlewares (de haut en bas)     sessions, CSRF, authentification...
   │
   ▼
URLconf : quelle vue pour /livres/3/ ?   (première règle qui correspond)
   │
   ▼
Vue ──► modèle (ORM) ──► base de données
   │
   └──► template ──► HTML
   │
   ▼
HttpResponse remonte par les middlewares (de bas en haut) ──► Navigateur
```

Quelques termes à définir :

- **WSGI et ASGI** : deux standards d'interface entre un serveur web et une application Python. Le projet généré contient un fichier pour chacun (`wsgi.py` et `asgi.py`), que le serveur de production utilise pour appeler Django.
- **Middleware** : une couche qui enveloppe le traitement des requêtes, comme un filtre de servlet côté Java. Chaque middleware reçoit la requête, appelle le suivant (`get_response`), puis peut modifier la réponse au retour. Les middlewares sont listés dans le réglage `MIDDLEWARE` et appliqués dans l'ordre de la liste à l'aller, en sens inverse au retour (image d'un oignon). L'ordre compte : le middleware d'authentification s'appuie sur la session, donc il doit venir après celui des sessions. Un middleware peut aussi répondre directement sans appeler le suivant : la vue n'est alors jamais atteinte.
- **URLconf** : le module Python (réglage `ROOT_URLCONF`) qui contient la liste `urlpatterns`. Django la parcourt dans l'ordre et s'arrête à la **première** règle qui correspond. La méthode HTTP n'intervient pas à ce stade : un GET et un POST arrivent à la même vue, c'est à elle de les distinguer. Si aucune règle ne correspond, Django appelle une vue d'erreur (404 par défaut).
- **ORM** (Object-Relational Mapping) : la couche qui traduit vos objets Python en requêtes SQL, comme JPA/Hibernate pour Java.

## Mise en place pas à pas

Versions de référence au moment de la rédaction : **Django 6.1** (la version 6.1.4 est indiquée comme dernière version stable sur le site officiel). Cette série 6.1 est compatible avec Python 3.12 à 3.15 d'après la FAQ d'installation. La version 5.2 est la version à support long (LTS), maintenue pour les correctifs de sécurité jusqu'en avril 2028 : les notions de cette leçon (MTV, URLconf, middlewares, ORM) s'y appliquent aussi.

### Étape 1 : environnement et projet

```bash
python -m venv .venv
source .venv/bin/activate        # sous Windows : .venv\Scripts\activate
python -m pip install Django
django-admin startproject bibliotheque biblio
cd biblio
python manage.py startapp catalogue
```

Un **environnement virtuel** (`venv`) isole les paquets du projet de ceux du système. La commande `startproject` prend un nom de projet et un dossier de destination : vous obtenez `manage.py` (l'outil en ligne de commande du projet) et un paquet `bibliotheque/` avec `settings.py`, `urls.py`, `wsgi.py` et `asgi.py`.

Distinction importante : un **projet** est l'ensemble de la configuration, une **application** (app) est un module fonctionnel réutilisable. Un projet contient plusieurs apps (ici `catalogue`, plus tard peut-être `emprunts`).

Déclarez l'app dans `bibliotheque/settings.py` :

```python
INSTALLED_APPS = [
    "catalogue.apps.CatalogueConfig",
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]
```

### Étape 2 : le modèle

`catalogue/models.py` :

```python
from django.db import models


class Livre(models.Model):
    titre = models.CharField(max_length=200)
    auteur = models.CharField(max_length=100)
    publie_le = models.DateField()

    def __str__(self):
        return self.titre
```

Chaque classe de modèle correspond à une table, chaque attribut à une colonne. Django enregistre les changements de structure sous forme de **migrations** (des fichiers Python qui décrivent l'évolution du schéma) :

```bash
python manage.py makemigrations catalogue   # crée catalogue/migrations/0001_initial.py
python manage.py migrate                    # applique les migrations à la base
```

La base par défaut est SQLite, fournie avec Python : rien d'autre à installer pour démarrer. Pour PostgreSQL ou MySQL, on change le réglage `DATABASES` et on installe le pilote correspondant.

### Étape 3 : les vues

`catalogue/views.py` :

```python
from django.shortcuts import get_object_or_404, render

from .models import Livre


def liste(request):
    livres = Livre.objects.order_by("-publie_le")
    return render(request, "catalogue/liste.html", {"livres": livres})


def detail(request, livre_id):
    livre = get_object_or_404(Livre, pk=livre_id)
    return render(request, "catalogue/detail.html", {"livre": livre})
```

`render()` charge un template, le remplit avec le dictionnaire de **contexte** (les variables que vous lui passez) et renvoie une réponse HTTP. `get_object_or_404()` cherche un enregistrement et déclenche automatiquement une erreur 404 s'il n'existe pas, ce qui évite d'écrire le test à la main.

### Étape 4 : les URL

Créez `catalogue/urls.py` :

```python
from django.urls import path

from . import views

app_name = "catalogue"
urlpatterns = [
    path("", views.liste, name="liste"),
    path("<int:livre_id>/", views.detail, name="detail"),
]
```

Dans `<int:livre_id>`, `int` est un **convertisseur** : il n'accepte que des entiers positifs (ou zéro) et passe la valeur à la vue sous forme d'`int`. Chaque route a un nom (`name`), et `app_name` crée un espace de noms pour éviter les collisions entre apps.

Branchez ce fichier dans `bibliotheque/urls.py` avec `include()`, qui retire la partie de l'URL déjà reconnue et transmet le reste au fichier inclus :

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("livres/", include("catalogue.urls")),
    path("admin/", admin.site.urls),
]
```

### Étape 5 : les templates

Les templates d'une app se rangent dans un sous-dossier portant le nom de l'app : `catalogue/templates/catalogue/liste.html`. Ce double nom évite qu'un template d'une app en masque un autre du même nom.

```html
{% if livres %}
  <ul>
  {% for livre in livres %}
    <li><a href="{% url 'catalogue:detail' livre.id %}">{{ livre.titre }}</a> ({{ livre.auteur }})</li>
  {% endfor %}
  </ul>
{% else %}
  <p>Aucun livre pour le moment.</p>
{% endif %}
```

La balise `{% url %}` construit le lien à partir du nom de la route : si vous changez l'adresse dans `urls.py`, tous les liens suivent.

### Étape 6 : tout lancer

```bash
python manage.py runserver
```

Ouvrez `http://127.0.0.1:8000/livres/`. Vous voyez le message « Aucun livre pour le moment ». Pour ajouter des données, ouvrez le shell Django (`python manage.py shell`) et utilisez l'ORM :

```python
from datetime import date
from catalogue.models import Livre

Livre.objects.create(titre="Les Misérables", auteur="Victor Hugo", publie_le=date(1862, 1, 1))
Livre.objects.filter(auteur__startswith="Victor")
```

Le double tiret bas `__startswith` est la syntaxe de Django pour exprimer un filtre (ici « commence par »).

## Bonnes pratiques et pièges courants

- **Une vue mince.** Gardez la logique métier hors des templates et évitez de la tasser dans les vues : un modèle, ou un module de services, convient mieux dès qu'elle grossit.
- **Ne pas oublier `migrate`.** Après chaque modification d'un modèle : `makemigrations`, relecture du fichier généré, puis `migrate`. Committez les fichiers de migration avec le code.
- **Respecter l'ordre des règles d'URL.** Django s'arrête à la première correspondance : une règle trop générale placée en tête cache les suivantes. Et la barre oblique finale fait partie de la règle : `<int:livre_id>/` l'exige, donc l'adresse écrite sans barre finale ne correspond pas telle quelle à ce motif.
- **Ne pas toucher à l'ordre de `MIDDLEWARE` sans savoir pourquoi.** Certains dépendent d'autres (authentification après sessions).
- **Nommer ses routes et utiliser `{% url %}`** plutôt que d'écrire les adresses en dur.
- **Le serveur `runserver` sert au développement uniquement.** Pour la production, on déploie derrière un serveur WSGI ou ASGI, et on utilise la base de données de production dès que le projet est sérieux (la documentation le recommande pour tout projet conséquent).
- **Une app = une responsabilité.** Mieux vaut plusieurs petites apps cohérentes qu'une seule énorme.

## En entretien

- **« Django est-il du MVC ? »** « Il reprend le même découpage mais le nomme MTV : le modèle gère les données, le template l'affichage, et la vue, qui correspond au contrôleur d'autres frameworks, choisit les données et le template. Le rôle de contrôleur est tenu par le framework, qui route la requête d'après le fichier d'URL. »
- **« Que se passe-t-il quand une requête arrive ? »** « Le serveur WSGI ou ASGI la remet à Django, elle traverse les middlewares, l'URLconf choisit la vue, la vue interroge l'ORM et rend un template, et la réponse repasse par les middlewares en sens inverse. »
- **« Django ou Spring Boot ? »** « Django mise sur la rapidité de mise en route, avec l'ORM, l'admin et l'authentification intégrés. Spring Boot demande plus de configuration mais offre un écosystème très présent en entreprise. Mon choix dépend de l'équipe, du reste du système et des compétences disponibles. »

## Mini-exercice (15 minutes)

1. Reproduisez le projet ci-dessus et ajoutez trois livres depuis le shell.
2. Écrivez le template `detail.html` qui affiche le titre, l'auteur et la date de publication, avec un lien de retour vers la liste (avec `{% url 'catalogue:liste' %}`).
3. Visitez `/livres/999/` : quel code obtenez-vous, et quelle ligne de la vue en est responsable ?
4. Bonus : écrivez un middleware sous forme de fonction qui affiche dans la console le chemin de chaque requête, ajoutez-le à `MIDDLEWARE`, puis déplacez-le en première position et en dernière position pour voir ce qui change.

## Sources

- [Téléchargement et versions de Django](https://djangoproject.com/download/)
- [Tutoriel Django 6.1, partie 1 : projet, vue et URL](https://docs.djangoproject.com/en/6.1/intro/tutorial01/)
- [Tutoriel Django 6.1, partie 2 : modèles et migrations](https://docs.djangoproject.com/en/6.1/intro/tutorial02/)
- [Tutoriel Django 6.1, partie 3 : vues et templates](https://docs.djangoproject.com/en/6.1/intro/tutorial03/)
- [Documentation : le répartiteur d'URL](https://docs.djangoproject.com/en/6.0/topics/http/urls/)
- [Documentation : les middlewares](https://docs.djangoproject.com/en/6.0/topics/http/middleware/)
- [Documentation : installer Django](https://docs.djangoproject.com/en/6.1/topics/install/)
- [FAQ d'installation : versions de Python compatibles](https://docs.djangoproject.com/en/6.1/faq/install/)
- [FAQ générale : MVC et MTV](https://docs.djangoproject.com/en/stable/faq/general/)
