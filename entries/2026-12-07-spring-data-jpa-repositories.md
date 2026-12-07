---
title: Spring Data JPA, des repositories sans SQL à écrire : requêtes dérivées, @Query et pagination
date: 2026-12-07
track: frameworks
topic: spring-data-jpa-repositories
level: intermédiaire
reading: 10
summary: Branchez votre API Spring Boot sur une base de données en déclarant de simples interfaces. Vous verrez comment Spring Data JPA fabrique les requêtes à partir des noms de méthodes, quand écrire la vôtre avec @Query, comment paginer, et quels pièges (transactions, chargement paresseux) guettent les débutants.
---

## Pourquoi c'est important

Dans la leçon précédente, l'API stockait ses livres dans une `Map` en mémoire : tout disparaissait au redémarrage. Une vraie application persiste ses données dans une base relationnelle. Le chemin classique en Java passe par **JPA** (*Jakarta Persistence API*), une spécification qui décrit comment **mapper** (faire correspondre) des classes Java à des tables SQL. **Hibernate** en est l'implémentation la plus répandue, et c'est celle qu'utilise Spring Boot par défaut. On parle d'**ORM** (*Object-Relational Mapping*, correspondance objet-relationnel).

Même avec JPA, il restait beaucoup de code répétitif : ouvrir un gestionnaire d'entités, écrire les mêmes méthodes « trouver par identifiant », « sauvegarder », « supprimer » pour chaque classe. **Spring Data JPA** supprime cette répétition : vous déclarez une **interface**, Spring génère l'implémentation au démarrage. C'est un sujet récurrent en entretien, parce qu'il touche au fonctionnement de l'accès aux données, et que ses pièges (requêtes en trop, transactions) distinguent un développeur qui a seulement copié un tutoriel de celui qui comprend ce qu'il fait.

## Comment ça marche

### Trois couches à distinguer

```
Votre code        Spring Data JPA        JPA / Hibernate        Base SQL
(interface)  ──►  (implémentation   ──►  (entités, requêtes) ──► (tables)
                   générée)
```

- Une **entité** est une classe Java annotée `@Entity` : chaque instance correspond à une ligne d'une table.
- Un **repository** est une interface qui donne accès aux entités d'un type. Vous ne l'implémentez pas.
- Au démarrage, Spring Boot cherche les entités et les repositories dans les packages de l'application (ceux de l'auto-configuration, vue dans la première leçon de la série), et crée un objet pour chaque interface trouvée.

### La hiérarchie des interfaces

Vous choisissez de quoi hériter selon ce dont vous avez besoin :

| Interface | Ce qu'elle apporte |
|---|---|
| `Repository<T, ID>` | Rien : une interface « marqueur » qui indique le type d'entité et le type de l'identifiant |
| `CrudRepository<T, ID>` | `save`, `findById` (qui renvoie un `Optional`), `findAll`, `count`, `delete`, `existsById` |
| `ListCrudRepository` | Comme `CrudRepository`, mais renvoie des `List` à la place d'`Iterable` |
| `PagingAndSortingRepository` | `findAll(Sort)` et `findAll(Pageable)` pour trier et paginer |
| `JpaRepository<T, ID>` | Hérite de `CrudRepository` et ajoute des méthodes propres à JPA |

Un conseil de conception : héritez du plus petit contrat qui suffit. Un repository qui n'a pas besoin de `delete` ne devrait pas l'exposer.

### Des noms de méthodes qui deviennent des requêtes

Le mécanisme le plus surprenant est la **requête dérivée** : Spring lit le nom de la méthode, le découpe et construit la requête. Le mot `By` marque le début des conditions, que l'on relie avec `And` et `Or`.

| Méthode | Ce qu'elle exprime |
|---|---|
| `findByIsbn(String isbn)` | livres dont l'ISBN est égal à la valeur |
| `findByAuteurAndPagesGreaterThan(...)` | auteur égal ET pages supérieures |
| `findByAuteurIgnoreCaseOrderByTitreAsc(...)` | sans tenir compte de la casse, trié par titre |
| `findTop3ByOrderByPagesDesc()` | les trois livres les plus longs |
| `existsByIsbn(String isbn)` | un booléen |
| `countByAuteur(String auteur)` | un nombre |

Les noms de propriétés suivent la casse Java de l'entité (`titre`, pas `TITRE`). Un nom de propriété contenant un souligné est réservé à la traversée manuelle d'une association, par exemple `findByAddress_ZipCode`. La documentation précise aussi que les méthodes `findById`, `existsById` et `deleteById` sont liées à l'identifiant quel que soit son nom : pour cibler une propriété nommée `id`, écrivez un nom plus descriptif comme `findUserById`.

## Mise en place pas à pas

Versions de référence au moment de la rédaction : **Spring Boot 4.2.0**, qui gère **Spring Data JPA 4.2.0**, **Hibernate ORM 7.4.15.Final** et **Jakarta Persistence 3.2.0** (versions gérées par Spring Boot, vous n'avez pas à les écrire dans votre `pom.xml`). Java 17 minimum.

### Étape 1 : les dépendances

Le starter regroupe Hibernate, Spring Data JPA et le support ORM de Spring. Pour apprendre, une base **embarquée** (qui tourne dans le processus Java, sans installation) suffit : H2.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

Aucune URL de connexion à configurer : devant une base embarquée sur le classpath, Spring Boot en crée une automatiquement.

### Étape 2 : l'entité

```java
@Entity
public class Livre {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String titre;

    @Column(nullable = false)
    private String auteur;

    @Column(unique = true)
    private String isbn;

    private int pages;

    protected Livre() { }          // exigé par JPA, pas pour votre usage

    public Livre(String titre, String auteur, String isbn, int pages) {
        this.titre = titre;
        this.auteur = auteur;
        this.isbn = isbn;
        this.pages = pages;
    }

    // getters (un setter seulement là où le métier l'autorise)
}
```

Trois points à retenir. L'entité a besoin d'un **constructeur sans argument** (JPA s'en sert pour recréer les objets lus en base), qu'on peut garder `protected` pour empêcher les mauvais usages. Un `record` ne convient donc pas pour une entité, alors qu'il convient très bien pour un DTO. Enfin, `@GeneratedValue` confie la création de l'identifiant à la base : il vaut `null` tant que l'objet n'est pas enregistré.

### Étape 3 : le repository

```java
public interface LivreRepository extends JpaRepository<Livre, Long> {

    Optional<Livre> findByIsbn(String isbn);

    boolean existsByIsbn(String isbn);

    List<Livre> findByAuteurIgnoreCaseOrderByTitreAsc(String auteur);

    List<Livre> findByPagesBetween(int min, int max);

    Page<Livre> findByAuteur(String auteur, Pageable pageable);
}
```

Il n'y a aucune implémentation, aucune annotation `@Repository` à ajouter : l'interface est détectée toute seule.

### Étape 4 : paginer

Charger « tous les livres » devient vite un problème dès que la table grossit. Un `Pageable` décrit la page demandée :

```java
Pageable demande = PageRequest.of(0, 20, Sort.by("titre").ascending());
Page<Livre> page = repository.findByAuteur("Camara Laye", demande);

page.getContent();        // les 20 livres de la première page
page.getTotalElements();  // le nombre total, toutes pages confondues
```

Les pages sont numérotées **à partir de zéro** : `PageRequest.of(1, 20)` est la deuxième page de vingt éléments. Choisissez bien le type de retour :

| Type | Requêtes exécutées | À utiliser quand |
|---|---|---|
| `List<T>` | une seule, sans métadonnées de page | vous voulez tout, ou un résultat déjà limité |
| `Slice<T>` | une seule, qui demande un élément de plus que la taille de page pour savoir s'il y a une suite | un bouton « charger la suite » suffit |
| `Page<T>` | la requête, plus un `COUNT` pour connaître le total | vous affichez « page 3 sur 12 » |

Le `COUNT` supplémentaire a un coût sur de grosses tables : si vous n'avez pas besoin du total, préférez `Slice`.

### Étape 5 : écrire sa propre requête avec @Query

Quand le nom de méthode devient illisible (`findByAuteurAndPagesGreaterThanAndTitreContainingOrderBy...`), passez à `@Query`. La requête est écrite en **JPQL** (*Jakarta Persistence Query Language*), un langage proche de SQL qui parle en classes et en propriétés plutôt qu'en tables et en colonnes.

```java
@Query("select l from Livre l where l.auteur = :auteur and l.pages > :min")
List<Livre> longsLivresDe(@Param("auteur") String auteur, @Param("min") int min);
```

Les valeurs sont toujours transmises comme **paramètres liés** (`:auteur`), jamais concaténées au texte de la requête : c'est ce qui protège de l'injection SQL, sujet de la leçon de cybersécurité du 27 novembre. La documentation indique qu'avec la version 4, la découverte des noms de paramètres grâce à l'option de compilation `-parameters` permet de se passer de `@Param`. Le garder reste explicite et sans risque.

Pour du SQL natif (fonctions propres à votre base), l'annotation `@NativeQuery` existe. Une requête native paginée demande en plus un `countQuery` pour calculer le total.

Pour modifier des lignes en masse sans les charger, on ajoute `@Modifying` :

```java
@Modifying(clearAutomatically = true)
@Query("update Livre l set l.pages = :pages where l.id = :id")
int corrigerPages(@Param("id") Long id, @Param("pages") int pages);
```

Une mise à jour de ce type passe directement en base et contourne la mémoire de JPA : les objets déjà chargés ne le savent pas. L'option `clearAutomatically = true` vide le gestionnaire d'entités après l'exécution, ce qui évite de relire des valeurs périmées. La documentation précise que ce n'est pas le comportement par défaut, car vider le gestionnaire jette aussi les modifications non encore envoyées à la base.

### Étape 6 : transactions

Une **transaction** regroupe plusieurs opérations en un tout : tout réussit, ou rien n'est enregistré. Ce que dit la documentation :

- Les méthodes héritées de `CrudRepository` sont transactionnelles : les lectures en mode lecture seule (`readOnly`), les autres écritures en transaction ordinaire.
- Les **méthodes de requête que vous déclarez** (dérivées ou `@Query`) n'ont **aucune** configuration transactionnelle par défaut.

Conséquence pratique : une méthode `@Modifying` doit être appelée depuis un code déjà transactionnel. La bonne place pour la frontière de la transaction est le **service**, qui représente une unité de travail complète :

```java
@Service
public class LivreService {

    private final LivreRepository repository;

    public LivreService(LivreRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public Livre ajouter(String titre, String auteur, String isbn, int pages) {
        if (repository.existsByIsbn(isbn)) {
            throw new IllegalStateException("ISBN déjà enregistré : " + isbn);
        }
        return repository.save(new Livre(titre, auteur, isbn, pages));
    }

    @Transactional(readOnly = true)
    public Page<Livre> parAuteur(String auteur, Pageable pageable) {
        return repository.findByAuteur(auteur, pageable);
    }
}
```

Le `@Transactional` ici est celui de Spring (`org.springframework.transaction.annotation`). L'indication `readOnly = true` est transmise au pilote JDBC comme une aide à l'optimisation ; avec Hibernate, Spring désactive aussi les contrôles de modifications inutiles.

### Étape 7 : tester le repository

Un test de repository n'a pas besoin de démarrer toute l'application : l'annotation `@DataJpaTest` ne charge que la partie persistance, avec une base embarquée. Depuis Spring Boot 4, les tests sont répartis en modules dédiés : le module `spring-boot-data-jpa-test` fournit cette annotation (vérifiez le nom du starter de test et l'import dans votre IDE, car ils ont changé par rapport aux tutoriels écrits pour Spring Boot 3).

```java
@DataJpaTest
class LivreRepositoryTest {

    @Autowired
    private LivreRepository repository;

    @Test
    void retrouveUnLivreParIsbn() {
        repository.save(new Livre("Les yeux de la statue", "Camara Laye", "978-0", 224));

        assertThat(repository.findByIsbn("978-0")).isPresent();
        assertThat(repository.existsByIsbn("inconnu")).isFalse();
    }
}
```

## Bonnes pratiques et pièges courants

- **Schéma de base de données.** Par défaut, Spring Boot ne crée automatiquement les tables **que** pour une base embarquée (H2, HSQL). Pour une base comme PostgreSQL ou MySQL, la propriété `spring.jpa.hibernate.ddl-auto` n'a pas de valeur « magique » : en production, on versionne le schéma avec un outil de migration (Flyway ou Liquibase) plutôt que de laisser Hibernate le modifier.
- **Open EntityManager in View.** Par défaut, Spring Boot enregistre un intercepteur qui garde la session ouverte pendant toute la requête web, afin que le chargement paresseux fonctionne jusque dans la sérialisation JSON. Cela masque des problèmes de conception et garde une connexion occupée plus longtemps. On le désactive avec `spring.jpa.open-in-view=false`, et on charge ce qu'il faut dans le service.
- **Le problème des « N+1 requêtes ».** Une association paresseuse (chargée seulement quand on y accède) parcourue dans une boucle déclenche une requête par élément : 1 pour la liste, puis N pour les détails. Surveillez le nombre de requêtes SQL émises pendant vos tests, et chargez les associations utiles d'un coup, par exemple avec `join fetch` dans une requête JPQL.
- **Ne pas exposer les entités.** Comme pour la validation, retournez des DTO : une entité reliée à d'autres peut entraîner des chargements en cascade, voire des boucles de sérialisation.
- **`save` n'est pas toujours nécessaire.** À l'intérieur d'une transaction, une entité chargée puis modifiée est enregistrée à la validation de la transaction (on appelle cela le **suivi des modifications**, *dirty checking*). Appeler `save` dessus est inoffensif mais superflu.
- **`findById` renvoie un `Optional`.** Traitez explicitement l'absence (`orElseThrow`) plutôt que d'appeler `get()` sans réfléchir.
- **Tri et entrées utilisateur.** La documentation signale que, avec `@Query`, un tri dynamique contenant des appels de fonction est rejeté par défaut. `JpaSort.unsafe` permet de le contourner : ne l'utilisez jamais avec une valeur venant du client.
- **Recherche avec `like`.** Si le motif vient de l'utilisateur, il doit être assaini pour qu'il ne contienne pas de jokers `%` et `_`. Spring Data fournit une fonction `escape` dans les expressions SpEL de `@Query` à cet effet, mais elle ne gère que ces deux jokers standards.
- **Noms de méthodes trop longs.** Au-delà de deux ou trois conditions, `@Query` est plus lisible et vérifié de la même façon au démarrage.

## En entretien

- **« Qu'est-ce qu'un repository Spring Data JPA ? »** « C'est une interface que je déclare, par exemple `JpaRepository<Livre, Long>`, et dont Spring génère l'implémentation au démarrage. J'obtiens gratuitement les opérations de base, et je peux ajouter des requêtes par le nom de la méthode ou avec `@Query`. »
- **« Quelle différence entre `Page` et `Slice` ? »** « `Page` exécute une requête de comptage en plus, pour connaître le total. `Slice` sait seulement s'il existe une page suivante, donc il coûte moins cher quand on n'a pas besoin du nombre total. »
- **« Où placez-vous la transaction, et pourquoi ? »** « Dans la couche service, parce qu'une unité de travail métier peut appeler plusieurs repositories : la transaction doit les englober tous, de sorte que tout réussisse ou que tout soit annulé. »
- **« C'est quoi le problème N+1 ? »** « Une liste d'entités avec une association chargée paresseusement : on fait une requête pour la liste, puis une par élément. On le détecte en comptant les requêtes SQL et on le corrige en chargeant l'association dans la même requête. »

## Mini-exercice (15 minutes)

1. Ajoutez `spring-boot-starter-data-jpa` et `h2` à votre projet de la leçon précédente, puis remplacez la `Map` du `LivreService` par le `LivreRepository` ci-dessus.
2. Créez trois livres de deux auteurs différents et appelez `findByAuteurIgnoreCaseOrderByTitreAsc` avec un auteur écrit en minuscules.
3. Ajoutez une méthode `findTop3ByOrderByPagesDesc()` et vérifiez qu'elle renvoie bien les trois livres les plus longs.
4. Rendez `GET /api/livres` paginé : acceptez les paramètres `page` et `size`, construisez un `PageRequest` et renvoyez un `Page` converti en DTO.
5. Écrivez une méthode `@Query` avec paramètre nommé qui renvoie les livres d'un auteur de plus de N pages, et testez-la avec `@DataJpaTest`.
6. Bonus : passez `spring.jpa.open-in-view` à `false` et vérifiez que votre API fonctionne toujours. Si une erreur de chargement paresseux apparaît, notez où le service aurait dû charger les données.

## Sources

- [Core concepts, documentation Spring Data JPA 4.2](https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html)
- [Defining Query Methods, documentation Spring Data JPA 4.2](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html)
- [JPA Query Methods (@Query, @Modifying, @Param), documentation Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Transactionality, documentation Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [SQL Databases, documentation Spring Boot](https://docs.spring.io/spring-boot/reference/data/sql.html)
- [Managed Dependency Coordinates, documentation Spring Boot 4.2](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)
- [Test modules, documentation Spring Boot 4.1](https://docs.spring.io/spring-boot/4.1/reference/testing/test-modules.html)
