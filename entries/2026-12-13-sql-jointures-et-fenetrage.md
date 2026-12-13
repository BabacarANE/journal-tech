---
title: SQL : jointures et fonctions de fenêtrage, croiser les tables sans fausser les chiffres
date: 2026-12-13
track: si-data
topic: sql-jointures-et-fenetrage
level: intermédiaire
reading: 10
summary: LEFT JOIN qui perd des lignes, total gonflé, cumul bizarre : les pièges classiques des jointures et des fonctions de fenêtrage, avec des requêtes testées sur PostgreSQL et des réponses prêtes pour l'entretien.
---

## Pourquoi c'est important

Dimanche dernier, on a découpé les données en plusieurs tables pour que chaque fait ne soit écrit qu'une fois. Il faut maintenant les recomposer à la lecture : c'est le rôle de la **jointure**, qui associe les lignes de deux tables selon une condition.

Vient ensuite l'analyse : « quelle est la dernière commande de chaque client ? », « quel est le chiffre d'affaires cumulé ? », « combien de plus que le mois précédent ? ». Les **fonctions de fenêtrage** (*window functions*) répondent à ces questions en calculant sur un ensemble de lignes voisines, sans les fusionner.

Ce duo est au cœur des tests techniques en data comme en fullstack. Et le danger n'est pas l'erreur de syntaxe, que la base signale : c'est la requête qui s'exécute et renvoie un chiffre faux.

## Comment ça marche

### Le jeu de données

Toutes les requêtes ont été exécutées sur PostgreSQL 16.15. La colonne `parrain_id` désigne le client qui en a parrainé un autre.

```sql
CREATE TABLE client (
  id         integer PRIMARY KEY,
  nom        text    NOT NULL,
  parrain_id integer REFERENCES client(id)   -- NULL : pas de parrain
);
CREATE TABLE commande (
  id            integer PRIMARY KEY,
  client_id     integer NOT NULL REFERENCES client(id),
  date_commande date    NOT NULL,
  montant       numeric(8,2) NOT NULL
);
CREATE TABLE paiement (
  id          integer PRIMARY KEY,
  commande_id integer NOT NULL REFERENCES commande(id),
  somme       numeric(8,2) NOT NULL
);

INSERT INTO client VALUES (1,'Awa',NULL), (2,'Bilal',1), (3,'Chloé',1), (4,'David',NULL);
INSERT INTO commande VALUES
  (101, 1, '2026-10-05', 120.00),
  (102, 2, '2026-10-18',  80.00),
  (103, 1, '2026-11-02',  50.00),
  (104, 3, '2026-11-02', 200.00),
  (105, 1, '2026-12-01',  90.00),
  (106, 2, '2026-12-08',  80.00);
INSERT INTO paiement VALUES (1,101,60.00), (2,101,60.00), (3,102,80.00), (4,104,200.00);
```

### Les types de jointure

| Jointure | Lignes conservées |
|---|---|
| `INNER JOIN` (ou `JOIN`) | Uniquement les paires qui respectent la condition |
| `LEFT JOIN` | Toutes les lignes de gauche, avec `NULL` à droite si rien ne correspond |
| `RIGHT JOIN` | Toutes les lignes de droite, l'inverse du précédent |
| `FULL JOIN` | Toutes les lignes des deux côtés |
| `CROSS JOIN` | Produit cartésien : chaque ligne de gauche avec chaque ligne de droite |

`NULL` est le marqueur SQL de la valeur absente ou inconnue. Retenez aussi qu'une jointure peut **multiplier** les lignes : un client avec trois commandes apparaît trois fois.

### Le modèle mental du fenêtrage

`GROUP BY` écrase chaque groupe en une seule ligne. Une fonction de fenêtrage, reconnaissable à sa clause `OVER`, garde toutes les lignes et ajoute une colonne calculée.

```text
fonction(...) OVER (
    PARTITION BY ...   -- découpe en groupes indépendants
    ORDER BY ...       -- ordonne les lignes dans chaque groupe
    ROWS | RANGE ...   -- le cadre : quelles lignes autour de la ligne courante
)
```

L'ordre logique d'évaluation explique beaucoup de surprises :

```text
FROM / JOIN -> WHERE -> GROUP BY -> HAVING -> fenêtrage -> ORDER BY -> LIMIT
```

## Mise en place pas à pas

### Étape 1 : INNER ou LEFT ?

```sql
SELECT c.nom, co.id, co.montant
FROM client c
LEFT JOIN commande co ON co.client_id = c.id
ORDER BY c.id, co.id;
```

On obtient 7 lignes : les 6 commandes, plus `David | NULL | NULL`. Avec un `JOIN` simple, David disparaît.

Pour compter les commandes, utilisez `COUNT(co.id)` et non `COUNT(*)` : le premier ignore les `NULL` et donne 0 pour David, le second compte sa ligne et donne 1.

### Étape 2 : ON ou WHERE, le piège numéro un

On veut tous les clients, avec leurs commandes de décembre s'ils en ont.

```sql
-- Condition dans ON : 4 lignes, Chloé et David restent avec NULL
SELECT c.nom, co.id
FROM client c
LEFT JOIN commande co
  ON co.client_id = c.id AND co.date_commande >= DATE '2026-12-01';

-- Condition dans WHERE : 2 lignes seulement (Awa et Bilal)
SELECT c.nom, co.id
FROM client c
LEFT JOIN commande co ON co.client_id = c.id
WHERE co.date_commande >= DATE '2026-12-01';
```

La condition du `ON` s'applique **pendant** la jointure. Celle du `WHERE` s'applique **après** : elle élimine les lignes remplies de `NULL`, et le `LEFT JOIN` se comporte alors comme un `INNER JOIN`.

### Étape 3 : ceux qui n'ont rien, et les auto-jointures

Trouver les lignes sans correspondance s'appelle une **anti-jointure**. `NOT EXISTS` l'exprime clairement :

```sql
SELECT c.nom FROM client c
WHERE NOT EXISTS (SELECT 1 FROM commande co WHERE co.client_id = c.id);
-- David
```

Une table peut aussi être jointe à elle-même, avec deux alias : c'est l'**auto-jointure**.

```sql
SELECT f.nom AS filleul, p.nom AS parrain
FROM client f
LEFT JOIN client p ON p.id = f.parrain_id;
```

Méfiez-vous en revanche de `NOT IN` quand la sous-requête peut contenir un `NULL`. Pour trouver les clients qui n'ont parrainé personne :

```sql
SELECT nom FROM client
WHERE id NOT IN (SELECT parrain_id FROM client);        -- 0 ligne !

SELECT c.nom FROM client c
WHERE NOT EXISTS (SELECT 1 FROM client f WHERE f.parrain_id = c.id);
-- Bilal, Chloé, David
```

La liste des parrains contient des `NULL`, c'est-à-dire des valeurs inconnues. La base ne peut donc pas affirmer qu'un identifiant n'y figure pas : la condition ne vaut jamais « vrai ».

### Étape 4 : le total gonflé

```sql
SELECT SUM(co.montant) AS facture, SUM(p.somme) AS encaisse
FROM commande co
LEFT JOIN paiement p ON p.commande_id = co.id;
-- facture = 740.00 (faux), encaisse = 400.00
```

La commande 101 a été payée en deux fois : la jointure la duplique, et ses 120 euros sont comptés deux fois. La solution est d'**agréger avant de joindre**, ici avec une CTE (*common table expression*, une requête nommée introduite par `WITH`) :

```sql
WITH paye AS (
  SELECT commande_id, SUM(somme) AS somme
  FROM paiement
  GROUP BY commande_id
)
SELECT SUM(co.montant) AS facture, SUM(paye.somme) AS encaisse
FROM commande co
LEFT JOIN paye ON paye.commande_id = co.id;
-- facture = 620.00, encaisse = 400.00
```

### Étape 5 : garder le détail et le total

```sql
SELECT client_id, id, montant,
       SUM(montant) OVER (PARTITION BY client_id) AS total_client,
       ROUND(100 * montant / SUM(montant) OVER (PARTITION BY client_id), 1) AS part_pct
FROM commande
ORDER BY client_id, id;
```

Chaque commande reste visible, avec le total de son client à côté. Pour Awa (total 260), la commande 101 pèse 46,2 %.

### Étape 6 : classer, et prendre le premier par groupe

Trois fonctions numérotent les lignes, et ne diffèrent que sur les ex æquo. En triant les montants par ordre décroissant :

| Montant | `row_number()` | `rank()` | `dense_rank()` |
|---|---|---|---|
| 200 | 1 | 1 | 1 |
| 120 | 2 | 2 | 2 |
| 90 | 3 | 3 | 3 |
| 80 | 4 | 4 | 4 |
| 80 | 5 | 4 | 4 |
| 50 | 6 | 6 | 5 |

La « dernière commande de chaque client » devient alors simple. Comme une fonction de fenêtrage est interdite dans `WHERE`, on la calcule d'abord dans une CTE, puis on filtre :

```sql
WITH classees AS (
  SELECT co.*,
         row_number() OVER (PARTITION BY client_id
                            ORDER BY date_commande DESC, id DESC) AS rn
  FROM commande co
)
SELECT c.nom, x.id, x.date_commande, x.montant
FROM client c
LEFT JOIN classees x ON x.client_id = c.id AND x.rn = 1
ORDER BY c.id;
-- Awa 105, Bilal 106, Chloé 104, David NULL
```

### Étape 7 : cumuls et comparaisons

```sql
SELECT id, date_commande, montant,
  SUM(montant) OVER (ORDER BY date_commande) AS cumul_defaut,
  SUM(montant) OVER (ORDER BY date_commande, id
      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumul_lignes
FROM commande
ORDER BY date_commande, id;
```

| id | date | montant | cumul_defaut | cumul_lignes |
|---|---|---|---|---|
| 101 | 05/10 | 120 | 120 | 120 |
| 102 | 18/10 | 80 | 200 | 200 |
| 103 | 02/11 | 50 | **450** | 250 |
| 104 | 02/11 | 200 | 450 | 450 |
| 105 | 01/12 | 90 | 540 | 540 |
| 106 | 08/12 | 80 | 620 | 620 |

Avec un `ORDER BY` et sans cadre explicite, le cadre par défaut est `RANGE UNBOUNDED PRECEDING` : il va du début de la partition jusqu'à la ligne courante **et ses ex æquo** (les *peers*). Les deux commandes du 2 novembre reçoivent donc le même cumul. `ROWS` compte, lui, ligne par ligne.

Enfin, `LAG` lit la ligne précédente (`LEAD` la suivante), pratique pour comparer deux mois :

```sql
WITH mois AS (
  SELECT date_trunc('month', date_commande)::date AS mois, SUM(montant) AS ca
  FROM commande
  GROUP BY 1
)
SELECT mois, ca,
       ca - LAG(ca) OVER w AS ecart,
       ROUND(AVG(ca) OVER (w ROWS BETWEEN 1 PRECEDING AND CURRENT ROW), 2) AS moyenne_2_mois
FROM mois
WINDOW w AS (ORDER BY mois)
ORDER BY mois;
```

| mois | ca | ecart | moyenne_2_mois |
|---|---|---|---|
| 2026-10-01 | 200 | NULL | 200 |
| 2026-11-01 | 250 | 50 | 225 |
| 2026-12-01 | 170 | -80 | 210 |

La clause `WINDOW` nomme une fenêtre pour éviter de la répéter.

## Bonnes pratiques et pièges courants

- **Vérifiez le nombre de lignes** après chaque jointure. S'il augmente sans que vous l'ayez prévu, vos sommes sont probablement fausses.
- **`DISTINCT` n'est pas un correctif.** Il masque les doublons à l'affichage sans traiter leur cause, et `SUM(DISTINCT montant)` supprimerait deux montants légitimement égaux.
- **Évitez `NATURAL JOIN`.** Il joint sur toutes les colonnes de même nom : en ajouter une dans une table peut changer le résultat sans toucher à la requête.
- **Départagez les ex æquo.** Ajoutez une colonne unique (`id`) au `ORDER BY` d'un `row_number()`, sinon la ligne retenue n'est pas garantie.
- **Attention à `last_value`.** Avec le cadre par défaut, il renvoie la fin du cadre courant, pas celle de la partition. Précisez `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
- **`LAG` regarde la ligne précédente, pas le mois précédent.** Si un mois sans vente manque dans les données, l'écart compare deux mois non consécutifs.
- **Vérifiez la version de votre moteur.** Les fonctions de fenêtrage existent aussi dans MySQL depuis la 8.0 et dans SQLite depuis la 3.25.0. PostgreSQL 19, sorti le 19 novembre 2026, ajoute `IGNORE NULLS` pour `lag`, `lead`, `first_value`, `last_value` et `nth_value` : cette option n'existe pas dans la version 16 utilisée ici.

## En entretien

- **« Différence entre INNER et LEFT JOIN ? »** : « INNER ne garde que les correspondances. LEFT garde toute la table de gauche et complète avec NULL. Je fais attention à ne pas filtrer la table de droite dans le WHERE, ce qui annulerait le LEFT JOIN. »
- **« GROUP BY ou fonction de fenêtrage ? »** : « GROUP BY réduit chaque groupe à une ligne. La fenêtre conserve le détail et ajoute le calcul à côté : total, rang, cumul ou comparaison avec la ligne précédente. »
- **« Comment obtenir la dernière commande de chaque client ? »** : « Un row_number() partitionné par client et trié par date décroissante dans une CTE, puis je garde le rang 1. »

## Mini-exercice (15 minutes)

Avec le jeu de données ci-dessus :

1. Affichez chaque client avec son total de commandes, `0` s'il n'en a aucune (indice : `COALESCE` remplace un `NULL` par une valeur).
2. Ajoutez une colonne de classement par total avec `dense_rank()`.
3. Pour chaque commande, calculez le nombre de jours depuis la commande précédente **du même client** (dans PostgreSQL, la différence de deux dates donne un nombre de jours).

Résultats attendus : totaux de 260 (Awa), 200 (Chloé), 160 (Bilal) et 0 (David) ; pour Awa, des écarts de 28 puis 29 jours, et 51 jours pour Bilal.

## Sources

- [PostgreSQL 19 : expressions de table et jointures](https://www.postgresql.org/docs/19/queries-table-expressions.html)
- [PostgreSQL 19 : tutoriel sur les fonctions de fenêtrage](https://postgresql.org/docs/19/tutorial-window.html)
- [PostgreSQL : liste des fonctions de fenêtrage](https://www.postgresql.org/docs/current/functions-window.htm)
- [PostgreSQL : syntaxe des appels et cadres de fenêtre](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
- [PostgreSQL 19 : sous-requêtes (IN, NOT IN, EXISTS)](https://www.postgresql.org/docs/19/functions-subquery.html)
- [PostgreSQL : annonce de la version 19](https://www.postgresql.org/about/news/postgresql-19-released-3449/)
- [SQLite : fonctions de fenêtrage](https://sqlite.org/windowfunctions.html)
- [MySQL : arrivée des fonctions de fenêtrage en 8.0.2](https://dev.mysql.com/blog-archive/mysql-8-0-2-introducing-window-functions/)
