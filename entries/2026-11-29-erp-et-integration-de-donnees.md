---
title: ERP et intégration de données : faire parler les applications sans recopier à la main
date: 2026-11-29
track: si-data
topic: erp-et-integration-de-donnees
level: intermédiaire
reading: 9
summary: Qu'est-ce qu'un ERP, et comment échanger des données avec lui sans créer de doublons ni écraser les bonnes valeurs ? On compare les styles d'intégration et on écrit en Python une synchronisation que l'on peut relancer sans risque.
---

## Pourquoi c'est important

Dans une organisation, la même information vit souvent à plusieurs endroits. Le prix d'un article est dans le logiciel de gestion, sur le site marchand, dans un tableur du service commercial et dans un tableau de bord. Si quelqu'un le recopie à la main, il finit par y avoir quatre prix différents, et personne ne sait lequel est le bon.

Deux réponses complémentaires existent. La première est l'**ERP** (*Enterprise Resource Planning*), appelé en français **PGI** (progiciel de gestion intégré). L'Office québécois de la langue française le définit comme un progiciel qui gère les processus d'une entreprise en intégrant l'ensemble de ses fonctions. Un **progiciel** est un logiciel prêt à l'emploi, vendu ou distribué à de nombreux clients, puis paramétré pour chacun.

La seconde est l'**intégration de données** : l'ensemble des moyens qui font circuler les données entre applications. Car même avec un ERP, il reste presque toujours d'autres outils à côté : une boutique en ligne, une application métier développée en interne, un outil de **BI** (*Business Intelligence*, l'analyse de données pour décider) comme Power BI.

En alternance, il y a de fortes chances qu'on vous demande de « récupérer les données de l'ERP » ou de « synchroniser les clients ». Cette leçon vous donne la méthode.

## Comment ça marche

### Un ERP : des modules, une base commune

Un ERP est découpé en **modules**, c'est-à-dire des briques fonctionnelles : comptabilité et finance, achats et ventes, stocks et logistique, production, ressources humaines et paie, gestion de projets. Leur point commun est une **base de données unique**. Quand une commande est validée, les modules stocks et comptabilité travaillent sur la même information, sans recopie.

```text
      ┌──────────────── ERP ─────────────────┐
      │  Ventes      Stocks     Comptabilité │
      │      \          |          /         │
      │       base de données commune        │
      └───────────────────┬──────────────────┘
                          │ intégration
           ┌──────────────┼───────────────┐
     Boutique web    Outil de BI    Application métier
```

Reliez-le à la leçon du 22 novembre sur l'urbanisation : l'ERP réalise souvent plusieurs blocs fonctionnels à la fois, et l'intégration correspond aux « réseaux » de la ville.

### Les données de référence : qui fait foi ?

Les **données de référence** (*master data*) sont les entités de base partagées par plusieurs applications : clients, fournisseurs, produits, salariés. La **gestion des données de référence** (MDM, *Master Data Management*) consiste à les garder cohérentes et exactes partout, avec des responsables clairement désignés.

Avant d'écrire la moindre ligne de code, décidez, pour chaque donnée, quelle application est le **maître** (la source qui fait foi). La décision peut se prendre champ par champ :

| Donnée sur un article | Application maître | Copie dans |
|---|---|---|
| Code, libellé, prix | ERP | Boutique, BI |
| Texte d'accroche du site | Boutique | aucune |
| Quantité en stock | ERP | Boutique |

Sans ce tableau, deux synchronisations finissent par s'écraser mutuellement.

### Quatre styles d'intégration

L'ouvrage *Enterprise Integration Patterns* distingue quatre grands styles. Le tableau reprend leurs noms ; la colonne « point de vigilance » est une aide à la décision pour débuter.

| Style | Principe | Point de vigilance |
|---|---|---|
| Transfert de fichiers | Une application produit un fichier, une autre le lit | Données en retard, format à surveiller |
| Base de données partagée | Plusieurs applications utilisent la même base | Un changement de schéma casse les voisins |
| Appel de procédure à distance | Une application appelle une fonction d'une autre, par exemple via une **API** (interface de programmation) | L'appelé doit être disponible |
| Messagerie | Les applications s'échangent des messages via un système intermédiaire | Plus d'infrastructure à comprendre et exploiter |

L'ouvrage propose de les comparer selon des critères comme le **couplage** (le degré de dépendance entre deux applications), la simplicité, le format des données et leur fraîcheur. Aucun style n'est le meilleur partout.

### Et pour l'analyse ?

Pour alimenter un entrepôt de données ou un tableau de bord, on parle d'**ETL** (*Extract, Transform, Load*) : on extrait les données, on les transforme dans un moteur à part, puis on les charge. En **ELT**, on charge d'abord, et la transformation se fait dans la destination. Nous y reviendrons dans une leçon dédiée.

Une autre technique est la **CDC** (*Change Data Capture*, capture des changements) : au lieu d'interroger sans cesse les tables, on lit le journal des transactions de la base pour détecter chaque insertion, modification ou suppression. L'outil open source Debezium procède ainsi ; sa version stable la plus récente est la 3.7 à la date de cette leçon.

## Mise en place pas à pas

Reprenons la librairie en ligne fictive. L'ERP exporte un fichier d'articles, et la boutique doit se mettre à jour. Nous utilisons le transfert de fichiers, avec la bibliothèque standard de Python. Le code a été testé avec **Python 3.13.18** et **SQLite 3.53.1**.

### Étape 1 : le fichier exporté

Créez `erp_articles.csv`. Un **CSV** est un fichier texte avec une ligne par enregistrement ; ici, les colonnes sont séparées par des points-virgules. La troisième ligne d'article est volontairement fausse.

```text
code_erp;libelle;prix_ht;modifie_le
LIV-001;Le petit guide SQL;18.50;2026-11-27T10:00:00
LIV-002;Python pour la data;27.00;2026-11-28T09:30:00
LIV-003;Architecture du SI;abc;2026-11-28T11:00:00
```

### Étape 2 : transformer et valider

Créez `sync_articles.py`. La première partie vérifie chaque ligne et la convertit au format de la boutique. Le prix est stocké en centimes, sous forme d'entier, pour éviter les erreurs d'arrondi des nombres à virgule flottante.

```python
import csv
import sqlite3
from datetime import datetime
from decimal import Decimal, InvalidOperation


def transformer(ligne):
    """Valide une ligne de l'ERP et la convertit au format de la boutique."""
    code = ligne["code_erp"].strip().upper()
    libelle = ligne["libelle"].strip()
    if not code or not libelle:
        raise ValueError("code ou libellé vide")
    try:
        centimes = Decimal(ligne["prix_ht"]) * 100
    except InvalidOperation:
        raise ValueError(f"prix illisible : {ligne['prix_ht']!r}")
    if not centimes.is_finite() or centimes < 0 or centimes % 1 != 0:
        raise ValueError(f"prix invalide : {ligne['prix_ht']!r}")
    date = datetime.fromisoformat(ligne["modifie_le"])
    return {
        "code_erp": code,
        "libelle": libelle,
        "prix_ht_centimes": int(centimes),
        "modifie_le": date.isoformat(timespec="seconds"),
    }
```

### Étape 3 : charger sans créer de doublons

On utilise un **upsert** (contraction de *update* et *insert*) : insérer la ligne si elle est nouvelle, la mettre à jour si elle existe. SQLite le propose depuis la version 3.24.0 avec `ON CONFLICT`. Le préfixe `excluded.` désigne la valeur que l'on essayait d'insérer. Ajoutez à la suite :

```python
UPSERT = """
INSERT INTO article (code_erp, libelle, prix_ht_centimes, modifie_le)
VALUES (:code_erp, :libelle, :prix_ht_centimes, :modifie_le)
ON CONFLICT (code_erp) DO UPDATE SET
    libelle          = excluded.libelle,
    prix_ht_centimes = excluded.prix_ht_centimes,
    modifie_le       = excluded.modifie_le
WHERE excluded.modifie_le > article.modifie_le
"""


def synchroniser(base, fichier):
    ecrites, inchangees, rejets = 0, 0, []
    with open(fichier, newline="", encoding="utf-8") as f, base:
        # start=2 : la ligne 1 du fichier contient les en-têtes
        for numero, ligne in enumerate(csv.DictReader(f, delimiter=";"), start=2):
            try:
                article = transformer(ligne)
            except ValueError as erreur:
                rejets.append((numero, str(erreur)))
                continue
            if base.execute(UPSERT, article).rowcount:
                ecrites += 1
            else:
                inchangees += 1
    return ecrites, inchangees, rejets


if __name__ == "__main__":
    base = sqlite3.connect("boutique.db")
    base.execute("""
        CREATE TABLE IF NOT EXISTS article (
            code_erp         TEXT PRIMARY KEY,
            libelle          TEXT NOT NULL,
            prix_ht_centimes INTEGER NOT NULL,
            modifie_le       TEXT NOT NULL,
            accroche_web     TEXT NOT NULL DEFAULT ''
        )
    """)
    ecrites, inchangees, rejets = synchroniser(base, "erp_articles.csv")
    print(f"écrites={ecrites} inchangées={inchangees} rejets={len(rejets)}")
    for numero, motif in rejets:
        print(f"  ligne {numero} : {motif}")
    base.close()
```

Trois choix comptent. La clé `code_erp` identifie l'article de façon stable. La clause `WHERE` empêche un ancien export d'écraser une donnée plus récente. La colonne `accroche_web`, dont la boutique est maître, n'apparaît jamais dans la mise à jour. Enfin, le bloc `with base` valide toutes les écritures ensemble, ou les annule si une erreur interrompt le traitement.

### Étape 4 : lancer deux fois

```bash
python sync_articles.py
python sync_articles.py
```

Résultat obtenu :

```text
écrites=2 inchangées=0 rejets=1
  ligne 4 : prix illisible : 'abc'
écrites=0 inchangées=2 rejets=1
  ligne 4 : prix illisible : 'abc'
```

La seconde exécution ne change rien : le traitement est **idempotent**, c'est-à-dire que le rejouer donne le même état final. C'est précieux quand un traitement de nuit plante et qu'il faut le relancer.

### Et avec une API ?

Beaucoup d'ERP exposent une API. Exemple avec Odoo 19.0, dont l'interface « JSON-2 » s'appelle sur `/json/2/<modèle>/<méthode>` avec une clé d'API. L'extrait suit la documentation officielle, mais **je ne l'ai pas exécuté** sur une instance Odoo.

```python
import json
import os
import urllib.request

requete = urllib.request.Request(
    f"{os.environ['ODOO_URL']}/json/2/res.partner/search_read",
    data=json.dumps({
        "domain": [["is_company", "=", True]],
        "fields": ["name"],
    }).encode(),
    headers={
        "Authorization": f"bearer {os.environ['ODOO_API_KEY']}",
        "Content-Type": "application/json; charset=utf-8",
    },
)
with urllib.request.urlopen(requete, timeout=30) as reponse:
    print(json.load(reponse))
```

La documentation précise que chaque appel s'exécute dans sa propre transaction, et que l'accès externe à l'API est réservé aux offres « Custom » d'Odoo. Elle déclare aussi dépréciées les anciennes interfaces XML-RPC et JSON-RPC (« déprécié » signifie appelé à disparaître) : avant de reprendre un vieux tutoriel, vérifiez le calendrier de retrait pour votre version.

## Bonnes pratiques et pièges courants

- **Ne pas écrire directement dans la base de l'ERP.** Vous contourneriez les contrôles de l'application et dépendriez de son schéma interne. Passez par ses API ou ses imports prévus.
- **Garder un identifiant commun.** Rapprocher des clients par leur nom produit des doublons (« Dupont SA » et « DUPONT S.A. »). Conservez l'identifiant de l'application maître.
- **Tracer les rejets.** Une ligne ignorée en silence est une erreur qu'on découvrira trop tard. Comptez, journalisez, prévenez quelqu'un.
- **Penser aux suppressions.** Notre script ajoute et met à jour, mais ne voit pas un article disparu du fichier. Il faut décider : comparer avec un export complet, ou recevoir un indicateur « archivé ».
- **Attention aux formats.** Séparateur, encodage, virgule ou point décimal, fuseau horaire : écrivez ces règles avec l'équipe qui produit les données. Notre script rejette `18,50`, volontairement.
- **Protéger les accès.** La clé d'API reste hors du code. Pour un traitement automatique, la documentation d'Odoo recommande un compte technique dédié avec les droits minimaux, et ses clés expirent au bout de trois mois au maximum : prévoyez leur renouvellement.
- **Limiter les données personnelles.** N'extrayez que les champs utiles au besoin (principe de minimisation, vu dans la leçon du 14 novembre sur le RGPD).

## En entretien

> **« Qu'est-ce qu'un ERP ? »** : « Un progiciel de gestion intégré : des modules (ventes, stocks, comptabilité, RH) qui partagent une base de données commune, ce qui évite de ressaisir la même information d'un service à l'autre. »

> **« Comment connecteriez-vous une application à un ERP ? »** : « Je commence par savoir quelle application fait foi pour chaque donnée et quelle fraîcheur est nécessaire. Ensuite je choisis : un fichier périodique si un léger retard est acceptable, une API ou des messages si le besoin est proche du temps réel. »

> **« Pourquoi une synchronisation doit-elle être idempotente ? »** : « Parce qu'un traitement peut échouer et être relancé. Avec un identifiant stable et un upsert, rejouer les mêmes données ne crée pas de doublons. »

## Mini-exercice (15 minutes)

1. Lancez le script, puis ajoutez à la main une accroche web dans `boutique.db`, avec votre outil SQLite habituel : `UPDATE article SET accroche_web = 'Idéal pour débuter' WHERE code_erp = 'LIV-001';`
2. Dans le CSV, changez le prix de `LIV-001` **et** sa date `modifie_le` pour une date plus récente. Relancez : le prix change, l'accroche reste.
3. Remettez une date ancienne avec un autre prix : vérifiez qu'il est ignoré.
4. Défi : affichez les codes présents dans la base mais absents du fichier. Que décideriez-vous d'en faire ?

Piste pour le défi : construisez un `set` Python des codes lus, un autre avec un `SELECT code_erp FROM article`, puis faites la différence. Attention, une ligne rejetée reste présente dans le fichier : elle ne doit pas être traitée comme une suppression.

## Sources

- Office québécois de la langue française, [progiciel de gestion intégré](https://vitrinelinguistique.oqlf.gouv.qc.ca/fiche-gdt/fiche/8874062/progiciel-de-gestion-integre).
- Journal du Net, [ERP ou PGI : définition, rôle et caractéristiques](https://www.journaldunet.com/web-tech/dictionnaire-du-webmastering/1445212-erp-ou-pgi-definition-role-et-caracteristiques/).
- Precisely, [Comprendre la gestion des Master Data (MDM)](https://www.precisely.com/fr/blog/gestion-des-donnees-unifiee/comprendre-la-gestion-des-master-data-mdm-et-son-role-dans-lintegrite-des-donnees/).
- Enterprise Integration Patterns, [Introduction to Integration Styles](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IntegrationStylesIntro.html).
- Microsoft Learn, [Extract, transform, load (ETL)](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl).
- Debezium, [connecteur PostgreSQL](https://debezium.io/documentation/reference/stable/connectors/postgresql.html).
- SQLite, [UPSERT](https://sqlite.org/lang_upsert.html).
- Odoo 19.0, [External JSON-2 API](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html).
