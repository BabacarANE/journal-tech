---
title: Entrepôt de données et modèle en étoile : organiser les données pour qu'on puisse les analyser
date: 2026-12-20
track: si-data
topic: entrepot-de-donnees-et-modele-en-etoile
level: intermédiaire
reading: 9
summary: Pourquoi une base d'application ne sert pas à faire du reporting, comment un modèle en étoile (faits, dimensions, grain) règle le problème, et comment garder l'historique quand un client déménage. Requêtes testées sur PostgreSQL 16.
---

## Pourquoi c'est important

Les deux derniers dimanches, on a normalisé des tables puis appris à les joindre en SQL. Cette organisation est excellente pour une **base transactionnelle** (dite OLTP, *Online Transaction Processing*), celle qui alimente une application : chaque information est écrite une seule fois, les écritures sont rapides et cohérentes.

Elle devient pénible dès qu'on veut **analyser**. Pour répondre à « quel chiffre d'affaires par mois et par catégorie de produit ? », il faut enchaîner cinq ou six jointures sur un schéma pensé pour l'application, que seuls ses développeurs comprennent. Sans compter que les requêtes d'analyse, lourdes, concurrencent celles des clients sur la même base.

Un **entrepôt de données** (*data warehouse*) est une base distincte, alimentée à intervalles réguliers depuis les systèmes sources, et conçue pour la lecture et l'agrégation. Sa forme classique est le **modèle en étoile**, celui que la documentation de Power BI recommande comme base d'un bon modèle. Savoir le dessiner et l'expliquer est un vrai atout en data analyse.

## Comment ça marche

Dans un modèle en étoile, chaque table est soit une table de faits, soit une dimension.

- Une **table de faits** enregistre des événements ou des observations : ventes, soldes de stock, relevés de température. Elle contient des colonnes numériques à agréger (les **mesures**) et des clés qui pointent vers les dimensions.
- Une **dimension** décrit le contexte : qui, quoi, où, quand. Produit, client, date. Elle contient peu de lignes et beaucoup de colonnes descriptives qui servent à filtrer et à regrouper.

```text
                 dim_date
                    |
 dim_produit ---- fait_vente ---- dim_client
```

La table de faits est au centre, les dimensions forment les branches. Les relations sont de type « un à plusieurs » : un produit, plusieurs lignes de vente. Dans Power BI, le côté « un » est toujours une dimension et le côté « plusieurs » toujours une table de faits.

### Le grain, la décision qui commande tout

Le **grain** est ce que représente exactement une ligne de la table de faits : une ligne de commande, une commande entière, un total par jour et par produit. La méthode de conception de Kimball (auteur de référence en modélisation dimensionnelle) tient en quatre décisions, dans cet ordre :

1. choisir le processus métier à modéliser (ici, les ventes) ;
2. fixer le grain ;
3. identifier les dimensions ;
4. identifier les faits.

Le grain vient avant le reste parce que lui seul détermine quelles dimensions et quelles mesures ont un sens. Un grain fin laisse toutes les options ouvertes : on peut toujours agréger vers le haut, jamais redescendre. Un grain ne se mélange pas : des données quotidiennes et annuelles vont dans des tables de faits séparées.

### Des mesures qu'on peut (ou non) additionner

Une mesure **additive** se somme sur toutes les dimensions : un montant de vente. Une mesure **semi-additive**, comme un solde de compte, se somme sur certaines dimensions mais pas sur le temps (on en fait plutôt une moyenne). Un prix unitaire ou un pourcentage ne s'additionne pas du tout : on préfère stocker les composantes (quantité et montant) et calculer le ratio à la lecture.

### Les clés de substitution

Chaque dimension reçoit une **clé de substitution** (*surrogate key*) : un entier sans signification métier, généré par l'entrepôt. La clé d'origine, dite **clé naturelle** (`produit_id`, `client_id`), est conservée à côté pour que le chargement retrouve la ligne source. Cette séparation protège l'entrepôt des changements du système source et rend possible l'historisation décrite plus bas.

## Mise en place pas à pas

Les requêtes ont été exécutées sur PostgreSQL 16.15. Le jeu de données reprend des ventes de produits.

### Étape 1 : la source normalisée

```sql
CREATE SCHEMA src; CREATE SCHEMA dwh;

CREATE TABLE src.categorie (id int PRIMARY KEY, nom text NOT NULL);
CREATE TABLE src.produit (id int PRIMARY KEY, nom text NOT NULL,
  categorie_id int NOT NULL REFERENCES src.categorie(id));
CREATE TABLE src.client (id int PRIMARY KEY, nom text NOT NULL, ville text NOT NULL);
CREATE TABLE src.commande (id int PRIMARY KEY,
  client_id int NOT NULL REFERENCES src.client(id), date_commande date NOT NULL);
CREATE TABLE src.ligne_commande (
  commande_id int REFERENCES src.commande(id), no_ligne int,
  produit_id int NOT NULL REFERENCES src.produit(id),
  quantite int NOT NULL, prix_unitaire numeric(8,2) NOT NULL,
  PRIMARY KEY (commande_id, no_ligne));

INSERT INTO src.categorie VALUES (1,'Informatique'),(2,'Bureau');
INSERT INTO src.produit VALUES (1,'Clavier',1),(2,'Souris',1),(3,'Cahier',2);
INSERT INTO src.client VALUES (1,'Awa','Paris'),(2,'Bilal','Lyon');
INSERT INTO src.commande VALUES (101,1,'2026-10-05'),(102,2,'2026-10-18'),
  (103,1,'2026-11-02'),(104,2,'2026-12-08');
INSERT INTO src.ligne_commande VALUES
  (101,1,1,1,40.00),(101,2,2,2,15.00),(102,1,3,5,3.00),
  (103,1,1,1,40.00),(104,1,2,1,15.00),(104,2,3,10,3.00);
```

### Étape 2 : les dimensions

Le grain choisi est **une ligne de commande**. Les dimensions sont la date, le produit et le client. Notez que la catégorie est **aplatie** dans `dim_produit` : on accepte la répétition pour éviter une jointure de plus.

```sql
CREATE TABLE dwh.dim_date (
  date_key int PRIMARY KEY, date_complete date NOT NULL UNIQUE,
  annee int NOT NULL, trimestre int NOT NULL, mois int NOT NULL);
INSERT INTO dwh.dim_date
SELECT to_char(d,'YYYYMMDD')::int, d, extract(year from d),
       extract(quarter from d), extract(month from d)
FROM generate_series(date '2026-10-01', date '2026-12-31', interval '1 day') AS g(d);

CREATE TABLE dwh.dim_produit (
  produit_key int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  produit_id int NOT NULL, nom_produit text NOT NULL, categorie text NOT NULL);
INSERT INTO dwh.dim_produit (produit_id, nom_produit, categorie)
SELECT p.id, p.nom, c.nom
FROM src.produit p JOIN src.categorie c ON c.id = p.categorie_id;
```

La dimension de date est la plus universelle : une ligne par jour, avec une clé entière au format `AAAAMMJJ` et les attributs qui servent aux regroupements (année, trimestre, mois, et en pratique jour de la semaine, jours fériés, etc.). Elle doit couvrir toutes les dates des faits, et même des dates futures si l'on suit des objectifs.

### Étape 3 : une dimension historisée (type 2)

Que se passe-t-il quand Awa déménage de Paris à Lille ? Si l'on écrase sa ville, ses anciennes commandes se retrouvent attribuées à Lille. Pour garder la vérité du moment, on utilise une **dimension à évolution lente** (*slowly changing dimension*, SCD) de **type 2** : à chaque changement, on ajoute une ligne et on referme l'ancienne.

```sql
CREATE TABLE dwh.dim_client (
  client_key int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  client_id int NOT NULL, nom text NOT NULL, ville text NOT NULL,
  date_debut date NOT NULL,
  date_fin date NOT NULL DEFAULT '9999-12-31',
  est_courant boolean NOT NULL DEFAULT true);
INSERT INTO dwh.dim_client (client_id, nom, ville, date_debut)
SELECT id, nom, ville, date '2026-10-01' FROM src.client;
```

La date de fin « 9999-12-31 » est une convention pour dire « toujours valable ». Les autres types courants sont le type 1 (on écrase, aucune histoire) et le type 3 (une colonne « valeur précédente », qui ne garde qu'un seul état passé).

### Étape 4 : la table de faits et son chargement

```sql
CREATE TABLE dwh.fait_vente (
  date_key    int NOT NULL REFERENCES dwh.dim_date,
  produit_key int NOT NULL REFERENCES dwh.dim_produit,
  client_key  int NOT NULL REFERENCES dwh.dim_client,
  numero_commande int NOT NULL, no_ligne int NOT NULL,
  quantite int NOT NULL, montant numeric(10,2) NOT NULL,
  PRIMARY KEY (numero_commande, no_ligne));

INSERT INTO dwh.fait_vente
SELECT dd.date_key, dp.produit_key, dc.client_key, co.id, l.no_ligne,
       l.quantite, l.quantite * l.prix_unitaire
FROM src.ligne_commande l
JOIN src.commande co     ON co.id = l.commande_id
JOIN dwh.dim_date dd     ON dd.date_complete = co.date_commande
JOIN dwh.dim_produit dp  ON dp.produit_id = l.produit_id
JOIN dwh.dim_client dc   ON dc.client_id = co.client_id
 AND co.date_commande >= dc.date_debut AND co.date_commande < dc.date_fin
ON CONFLICT DO NOTHING;
```

La dernière jointure est le cœur du type 2 : on associe la vente à la **version du client valide à la date de la vente**. Les numéros `numero_commande` et `no_ligne`, gardés dans la table de faits sans dimension dédiée, forment ce qu'on appelle une **dimension dégénérée** : un identifiant utile pour retrouver la ligne, mais sans attributs à décrire. Ce premier chargement produit 6 lignes pour 170,00 € de chiffre d'affaires.

### Étape 5 : le déménagement, puis l'analyse

```sql
UPDATE src.client SET ville = 'Lille' WHERE id = 1;
-- côté entrepôt : on referme la version courante, puis on insère la nouvelle
UPDATE dwh.dim_client SET date_fin = DATE '2026-11-20', est_courant = false
 WHERE client_id = 1 AND est_courant;
INSERT INTO dwh.dim_client (client_id, nom, ville, date_debut)
VALUES (1, 'Awa', 'Lille', '2026-11-20');

INSERT INTO src.commande VALUES (105, 1, '2026-12-01');
INSERT INTO src.ligne_commande VALUES (105, 1, 1, 2, 40.00);
```

Après avoir relancé le même chargement des faits (la clause `ON CONFLICT DO NOTHING` ignore les lignes déjà présentes, grâce à la clé primaire), l'entrepôt contient 7 lignes pour 250,00 €. Le chiffre d'affaires par mois et par catégorie se lit en deux jointures, quelle que soit la complexité de la source :

```sql
SELECT d.annee, d.mois, p.categorie, SUM(f.montant) AS ca
FROM dwh.fait_vente f
JOIN dwh.dim_date d    USING (date_key)
JOIN dwh.dim_produit p USING (produit_key)
GROUP BY d.annee, d.mois, p.categorie
ORDER BY d.annee, d.mois, p.categorie;
```

| annee | mois | categorie | ca |
|---|---|---|---|
| 2026 | 10 | Bureau | 15.00 |
| 2026 | 10 | Informatique | 70.00 |
| 2026 | 11 | Informatique | 40.00 |
| 2026 | 12 | Bureau | 30.00 |
| 2026 | 12 | Informatique | 95.00 |

Et grâce au type 2, le chiffre d'affaires par ville reflète la réalité du moment : `Paris` 110,00, `Lille` 80,00, `Lyon` 60,00. Les trois premières commandes d'Awa restent à Paris, seule la commande du 1er décembre va à Lille.

## Bonnes pratiques et pièges courants

- **Déclarez le grain par écrit** avant de créer la moindre table, et vérifiez-le : une clé primaire sur les colonnes qui définissent le grain évite les doublons silencieux.
- **Piège du type 2 : oublier la condition de date au chargement.** Sur notre exemple, joindre `dim_client` sur `client_id` seul donne 11 lignes et 440 € au lieu de 7 lignes et 250 €, car chaque vente d'Awa est comptée une fois par version. Le total est faux sans qu'aucune erreur n'apparaisse.
- **Ne mélangez pas faits et dimensions** dans une même table, ni deux grains dans une même table de faits.
- **Préférez une dimension aplatie à un flocon.** Le schéma en flocon (*snowflake*) découpe une dimension en plusieurs tables normalisées (produit, sous-catégorie, catégorie). La documentation de Power BI recommande en général une seule table dénormalisée : moins de tables à charger, des chaînes de filtres plus courtes et des hiérarchies possibles.
- **Plusieurs rôles pour une même dimension.** Une vente a une date de commande et une date de livraison : c'est la même dimension de date utilisée sous deux rôles. Dans Power BI, une seule relation peut être active entre deux tables ; l'approche conseillée est de dupliquer la table de dates, une par rôle, car elle est petite.
- **Les contraintes ne sont pas toujours vérifiées.** Dans l'entrepôt Fabric de Microsoft, les clés étrangères existent mais ne sont pas imposées : c'est au processus de chargement de contrôler l'intégrité référentielle.
- **Power BI ne fabrique pas l'historique type 2 à lui seul** : si le besoin existe, il faut un entrepôt et un chargement qui préparent la table historisée.
- **Un entrepôt n'est pas une copie de la source** : il est modélisé pour une question métier, et on le recharge selon un rythme décidé avec les utilisateurs (nuit, heure, flux continu).

## En entretien

- **« Qu'est-ce qu'un modèle en étoile ? »** : « Une table de faits au centre, qui contient les mesures et les clés, entourée de dimensions qui décrivent le contexte : date, produit, client. Le modèle est optimisé pour la lecture, avec peu de jointures et des relations un-à-plusieurs. »
- **« C'est quoi le grain ? »** : « Ce que représente une ligne de la table de faits. Je le fixe en premier, et plutôt fin, parce qu'on peut agréger vers le haut mais pas redescendre. »
- **« Comment gérer le déménagement d'un client dans un entrepôt ? »** : « Avec une dimension de type 2 : je ferme la ligne courante avec une date de fin et j'ajoute une nouvelle ligne avec une nouvelle clé de substitution. Les faits anciens restent liés à l'ancienne version. »

## Mini-exercice (15 minutes)

Avec le jeu de données ci-dessus (sur PostgreSQL ou SQLite) :

1. Ajoutez un produit « Écran » (catégorie Informatique) et deux ventes en décembre, puis rechargez `dim_produit` et `fait_vente` sans créer de doublons.
2. Écrivez la requête qui donne le chiffre d'affaires par trimestre et par ville du client.
3. Faites déménager Bilal de Lyon à Marseille au 5 décembre (fermez sa version courante puis ajoutez la nouvelle, comme pour Awa), puis ajoutez une commande de Bilal le 10 décembre. Vérifiez que sa commande 104, du 8 décembre, a bien été chargée avec `Lyon`, et que la nouvelle commande, une fois chargée, est rattachée à `Marseille`.

Indice pour le 3 : la commande 104 a été chargée avant le déménagement, donc elle garde sa clé de substitution d'origine. Les faits déjà chargés ne sont jamais modifiés.

## Sources

- [Kimball Group : le processus de conception en quatre étapes](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/four-4-step-design-process/)
- [Kimball Group : tables de faits et tables de dimensions](https://www.kimballgroup.com/2003/01/fact-tables-and-dimension-tables/)
- [Kimball Group : liste des techniques de modélisation dimensionnelle](https://www.kimballgroup.com/techniques/dimensional-modeling-techniques/)
- [Microsoft Learn : comprendre le schéma en étoile et son importance pour Power BI](https://learn.microsoft.com/en-gb/power-bi/guidance/star-schema)
- [Microsoft Learn : modélisation dimensionnelle dans Fabric Warehouse, tables de dimensions](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-dimension-tables)
- [Microsoft Learn : vue d'ensemble de la modélisation dimensionnelle dans Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-overview)
- [Microsoft Learn : implémenter des dimensions à évolution lente](https://learn.microsoft.com/en-gb/training/modules/design-dimensional-models-fabric/5-implement-slowly-changing-dimensions)
