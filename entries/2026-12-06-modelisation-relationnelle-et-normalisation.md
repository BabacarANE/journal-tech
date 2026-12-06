---
title: Modélisation relationnelle et normalisation : ranger ses données pour qu'elles restent justes
date: 2026-12-06
track: si-data
topic: modelisation-relationnelle-et-normalisation
level: intermédiaire
reading: 9
summary: Pourquoi un gros tableau « fourre-tout » finit par se contredire, et comment le modèle relationnel (tables, clés, contraintes) et la normalisation (1NF, 2NF, 3NF) l'évitent. Avec un schéma SQL testé sur PostgreSQL.
---

## Pourquoi c'est important

Dimanche dernier, on a vu qu'un ERP centralise les données de l'entreprise dans une base commune. Reste une question : comment organiser les données *à l'intérieur* de cette base ? C'est le rôle de la **modélisation**, c'est-à-dire la conception de la structure (les tables, leurs colonnes, leurs liens) avant d'y stocker quoi que ce soit.

Le réflexe du débutant est de tout mettre dans un seul grand tableau, comme dans un tableur : une ligne par produit commandé, avec le nom du client, son email, sa ville, le libellé et le prix du produit. Ça marche le premier jour. Puis les ennuis arrivent :

- le prix du clavier est recopié sur 5 000 lignes, et une mise à jour oubliée en laisse quelques-unes avec l'ancien prix ;
- impossible d'enregistrer un nouveau produit tant qu'il n'a pas été commandé, ou un nouveau client tant qu'il n'a rien acheté ;
- en supprimant la dernière commande d'un client, on efface aussi toute trace de son existence.

Ces trois symptômes portent des noms : anomalie de **mise à jour**, d'**insertion** et de **suppression**. La **normalisation** est la méthode qui les supprime à la source : on découpe les données en tables où chaque fait n'est écrit qu'à un seul endroit.

Pour un poste en alternance (développement fullstack ou data), c'est un sujet qui revient tout le temps : vous concevez des tables avec un ORM (Django, JPA, Eloquent), vous interrogez une base en SQL, vous alimentez Power BI. Comprendre pourquoi un schéma est bien ou mal construit fait la différence.

## Comment ça marche

### Le modèle relationnel en bref

Le **modèle relationnel** a été proposé par Edgar F. Codd en 1970 dans l'article *A Relational Model of Data for Large Shared Data Banks*. Ses briques :

- une **table** (relation) regroupe des faits de même nature : des clients, des produits ;
- une **ligne** (n-uplet) décrit une occurrence : un client précis ;
- une **colonne** (attribut) décrit une propriété : l'email ;
- une **clé primaire** identifie chaque ligne de façon unique ;
- une **clé étrangère** est une colonne qui référence la clé primaire d'une autre table, et matérialise le lien entre les deux ;
- une **contrainte** est une règle que la base fait respecter elle-même (valeur obligatoire, valeur unique, valeur positive, référence existante).

Dans le monde francophone, on enseigne souvent la méthode **Merise** : un modèle conceptuel de données (MCD, le dessin des entités et de leurs associations), traduit en modèle logique (MLD, les tables et les clés), puis en modèle physique (le SQL de votre SGBD). Le raisonnement de cette leçon se place au niveau logique.

### La normalisation : une idée, trois paliers

Codd a aussi formalisé la normalisation : 1NF en 1970, 2NF et 3NF en 1971, et la forme de Boyce-Codd (BCNF) en 1974 avec Raymond Boyce. Elle repose sur la notion de **dépendance fonctionnelle** : une colonne A détermine une colonne B si, pour une valeur donnée de A, il n'existe qu'une seule valeur possible de B. Exemple : le code produit détermine son libellé.

| Forme | Règle | Ce qu'elle corrige |
|---|---|---|
| 1NF | Chaque cellule contient une seule valeur (pas de liste « Clavier, Souris » dans une case) | Colonnes multivaluées |
| 2NF | Chaque colonne non clé dépend de **toute** la clé, pas d'une partie de celle-ci | Données répétées dès que la clé est composée |
| 3NF | Chaque colonne non clé dépend **uniquement** de la clé, pas d'une autre colonne non clé | Dépendances « en cascade » |
| BCNF | Variante plus stricte de la 3NF : toute dépendance non triviale part d'une clé (ou d'un ensemble contenant une clé) | Cas rares de clés candidates qui se chevauchent |

Une formule mnémotechnique très répandue résume les trois premières : **la clé, toute la clé, rien que la clé**. En pratique, atteindre la 3NF suffit presque toujours pour une base transactionnelle (celle d'une application métier).

## Mise en place pas à pas

Reprenons un exemple de commandes. Les requêtes ci-dessous ont été exécutées sur PostgreSQL 16.15 ; l'essentiel (types, `REFERENCES`, `CHECK`) se retrouve dans les autres SGBD (systèmes de gestion de bases de données), mais la colonne d'identité `GENERATED ALWAYS AS IDENTITY` s'écrit différemment selon le moteur. Sur SQLite, il faut en plus activer les clés étrangères avec `PRAGMA foreign_keys = ON`.

### Étape 1 : le tableau fourre-tout

```sql
CREATE TABLE commande_brute (
  num_commande    int,
  date_commande   date,
  client_email    text,
  client_nom      text,
  client_ville    text,
  produit_code    text,
  produit_libelle text,
  prix_unitaire   numeric(8,2),
  quantite        int
);

INSERT INTO commande_brute VALUES
 (1, '2026-12-01', 'awa@example.org', 'Awa Diop', 'Lyon', 'CLA-01', 'Clavier', 49.90, 1),
 (1, '2026-12-01', 'awa@example.org', 'Awa Diop', 'Lyon', 'SOU-02', 'Souris',  19.90, 2),
 (2, '2026-12-03', 'awa@example.org', 'Awa Diop', 'Lyon', 'CLA-01', 'Clavier', 49.90, 1);
```

Repérons les dépendances. La clé naturelle de cette table est le couple (`num_commande`, `produit_code`). Or :

- `produit_code` seul détermine `produit_libelle` : dépendance sur une **partie** de la clé, donc 2NF violée ;
- `num_commande` seul détermine la date et le client : même problème ;
- `client_email` détermine le nom et la ville : le client est décrit à chaque ligne.

Provoquons l'anomalie de mise à jour : on change le prix du clavier sur une seule ligne.

```sql
UPDATE commande_brute SET prix_unitaire = 54.90
WHERE num_commande = 1 AND produit_code = 'CLA-01';

SELECT produit_code, prix_unitaire FROM commande_brute WHERE produit_code = 'CLA-01';
-- CLA-01 | 49.90
-- CLA-01 | 54.90   <- le même produit a maintenant deux prix
```

Rien dans la base n'empêche cette incohérence : elle est possible parce que la structure l'autorise.

### Étape 2 : découper selon les dépendances

On crée une table par « sujet » : client, produit, commande, et une table de liaison pour le contenu d'une commande (une commande contient plusieurs produits, un produit figure dans plusieurs commandes : c'est une association **plusieurs-à-plusieurs**, toujours réalisée par une table intermédiaire).

```sql
CREATE TABLE client (
  id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  nom   text NOT NULL,
  ville text NOT NULL
);

CREATE TABLE produit (
  code           text PRIMARY KEY,
  libelle        text NOT NULL,
  prix_catalogue numeric(8,2) NOT NULL CHECK (prix_catalogue >= 0)
);

CREATE TABLE commande (
  id            integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  client_id     integer NOT NULL REFERENCES client(id) ON DELETE RESTRICT,
  date_commande date NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE ligne_commande (
  commande_id   integer NOT NULL REFERENCES commande(id) ON DELETE CASCADE,
  produit_code  text    NOT NULL REFERENCES produit(code),
  quantite      integer NOT NULL CHECK (quantite > 0),
  prix_unitaire numeric(8,2) NOT NULL CHECK (prix_unitaire >= 0),
  PRIMARY KEY (commande_id, produit_code)
);
```

Quelques points de lecture :

- `PRIMARY KEY` impose en une fois « obligatoire » et « unique ». Ici, `id` est une **clé de substitution** (*surrogate key*) générée par la base, par opposition à `code`, une **clé naturelle** qui existe dans le métier.
- `UNIQUE` sur l'email empêche deux clients avec la même adresse sans en faire la clé primaire (un email peut changer).
- `ligne_commande` a une **clé primaire composée** : un produit ne peut apparaître qu'une fois par commande.
- `prix_unitaire` apparaît dans `ligne_commande` *et* `prix_catalogue` dans `produit` : ce n'est pas un doublon, ce sont deux faits différents. Le premier est le prix **au moment de la commande** (il ne doit jamais changer rétroactivement), le second est le prix actuel du catalogue.

### Étape 3 : laisser la base faire respecter les règles

```sql
-- Produit inexistant
INSERT INTO ligne_commande VALUES (1, 'XXX', 1, 1);
-- ERROR: violates foreign key constraint "ligne_commande_produit_code_fkey"

-- Quantité nulle
INSERT INTO ligne_commande VALUES (1, 'CLA-01', 0, 49.90);
-- ERROR: violates check constraint "ligne_commande_quantite_check"

-- Même produit deux fois dans la même commande
INSERT INTO ligne_commande VALUES (1, 'CLA-01', 3, 49.90);
-- ERROR: duplicate key value violates unique constraint "ligne_commande_pkey"

-- Supprimer un client qui a des commandes
DELETE FROM client WHERE id = 1;
-- ERROR: violates foreign key constraint "commande_client_id_fkey"
```

Les trois comportements de `ON DELETE` utilisés ici :

- `RESTRICT` : refuse de supprimer la ligne parente tant que des lignes enfants la référencent (choix prudent pour les clients) ;
- `CASCADE` : supprime aussi les lignes enfants (logique pour le contenu d'une commande, qui n'a pas de sens sans elle) ;
- `NO ACTION`, le comportement par défaut : proche de `RESTRICT`, la vérification pouvant être différée.

Supprimer la commande 1 supprime bien ses deux lignes (la table `ligne_commande` n'en contient plus qu'une). Et une jointure reconstitue la vue d'ensemble :

```sql
SELECT c.nom, co.id AS commande, p.libelle, l.quantite,
       l.quantite * l.prix_unitaire AS total
FROM client c
JOIN commande co        ON co.client_id = c.id
JOIN ligne_commande l   ON l.commande_id = co.id
JOIN produit p          ON p.code = l.produit_code
ORDER BY co.id;
```

La jointure (leçon à venir au programme) est le pendant de la normalisation : on éclate les données pour les rendre fiables, on les recompose à la lecture.

### Un exemple de 3NF

Dans une table `employe(id, nom, code_dept, nom_dept)`, la colonne `nom_dept` dépend de `code_dept`, qui n'est pas la clé : c'est une dépendance transitive (id → code_dept → nom_dept). Renommer un département obligerait à modifier toutes les lignes de ses employés. Solution : une table `departement(code, nom)` et une clé étrangère `code_dept` dans `employe`.

## Bonnes pratiques et pièges courants

- **Commencer par les dépendances, pas par les tables.** Listez ce qui détermine quoi (« le code produit détermine le libellé ») avant de dessiner.
- **Mettre les règles dans la base, pas seulement dans le code.** Une application peut avoir un bug, être contournée par un script ou doublée par une autre. Clés, `NOT NULL`, `UNIQUE`, `CHECK` et clés étrangères protègent les données quel que soit l'appelant.
- **Choisir sciemment ses clés.** Une clé de substitution est stable ; une clé naturelle (email, numéro de sécurité sociale) peut changer ou ne pas être unique. Un `UNIQUE` sur le champ naturel complète la clé de substitution.
- **Indexer les clés étrangères côté enfant.** Dans PostgreSQL, la clé primaire reçoit automatiquement un index, mais pas une clé étrangère : vérifiez les performances des jointures et des suppressions sur les colonnes qui référencent d'autres tables.
- **Piège : un historique n'est pas une redondance.** Le prix payé, l'adresse de livraison d'une commande passée doivent être figés dans la commande, sinon l'historique se réécrit tout seul.
- **Piège : normaliser à l'excès.** Dix tables pour un simple carnet d'adresses rendent le SQL pénible sans rien apporter.
- **La dénormalisation est un choix, pas une erreur.** Pour l'analyse (entrepôt de données, tableaux de bord), on regroupe volontairement des données dans de grandes tables pour lire vite. C'est le sujet d'une prochaine leçon sur le modèle en étoile. La règle : normaliser d'abord, dénormaliser ensuite en connaissance de cause.
- **Avec un ORM, le schéma reste votre responsabilité.** Django, JPA ou Eloquent génèrent les tables à partir de vos modèles, mais ils ne sauront pas deviner que `nom_dept` n'a rien à faire dans `employe`.

## En entretien

- **« Pourquoi normaliser ? »** : « Pour que chaque fait ne soit stocké qu'une fois. On évite ainsi les incohérences à la mise à jour, et l'impossibilité d'insérer ou de supprimer une information sans en toucher une autre. Je vise en général la 3NF pour la base transactionnelle. »
- **« Et la dénormalisation ? »** : « C'est un choix assumé, surtout pour la lecture analytique (modèle en étoile, Power BI), où la performance et la simplicité de requête priment sur l'écriture. Je pars d'un modèle propre avant de dénormaliser. »
- **« Qu'est-ce qu'une clé étrangère et pourquoi `ON DELETE` compte ? »** : « C'est une colonne qui référence la clé d'une autre table et garantit l'intégrité référentielle. Le comportement à la suppression se décide selon le métier : `RESTRICT` pour un client avec des commandes, `CASCADE` pour les lignes d'une commande supprimée. »

## Mini-exercice (15 minutes)

Voici une table de gestion de stages :

`stage(id_etudiant, nom_etudiant, id_entreprise, nom_entreprise, ville_entreprise, tuteur, date_debut)`

1. Une entreprise accueille plusieurs étudiants, et un étudiant peut effectuer plusieurs stages dans la même entreprise. Identifiez les dépendances fonctionnelles (qui détermine quoi ?) et dites quelle(s) forme(s) normale(s) la table viole.
2. Proposez 3 tables avec leurs clés primaires et étrangères.
3. Écrivez le SQL (`CREATE TABLE` avec `PRIMARY KEY`, `REFERENCES`, `NOT NULL`, et un `CHECK` pour imposer qu'un stage ne démarre pas avant 2000) et testez-le sur PostgreSQL, ou sur SQLite en ajoutant `PRAGMA foreign_keys = ON;`.
4. Vérifiez que l'insertion d'un stage pour une entreprise inexistante est refusée.

## Sources

- [PostgreSQL 18 : chapitre Data Definition (tables, contraintes, clés étrangères)](https://www.postgresql.org/docs/18/ddl.html)
- [Wikipédia : Database normalization (historique de Codd, définitions des formes normales, anomalies)](https://en.wikipedia.org/wiki/Database_normalization)
- Edgar F. Codd, *A Relational Model of Data for Large Shared Data Banks*, Communications of the ACM, 1970 (référence citée par l'article ci-dessus)
