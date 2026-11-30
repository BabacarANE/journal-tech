---
title: Spring Boot, une API REST propre : contrôleurs, validation et erreurs lisibles
date: 2026-11-30
track: frameworks
topic: spring-boot-api-rest-controleurs-et-validation
level: débutant
reading: 10
summary: Construisez une petite API REST qui refuse les données invalides avant qu'elles n'atteignent votre métier, répond avec les bons codes HTTP et renvoie des erreurs qu'un front-end peut réellement exploiter.
---

## Pourquoi c'est important

Une **API REST** est une porte d'entrée HTTP : un client (une application React ou Vue.js, un mobile, un autre serveur) manipule des **ressources** (des livres, des commandes, des utilisateurs) à l'aide d'URL et de verbes HTTP. C'est le quotidien d'un développeur fullstack.

Le piège classique : un code qui fonctionne tant que le client est bien élevé. Que se passe-t-il s'il envoie un titre vide, un nombre de pages négatif ou un identifiant inexistant ? Sans précaution, on enregistre des données absurdes, ou l'on renvoie une erreur illisible. Or tout ce qui vient de l'extérieur doit être considéré comme non fiable, même quand le formulaire du front-end vérifie déjà la saisie : rien n'oblige un client à passer par ce formulaire.

Spring Boot fournit trois outils pour cela : le **contrôleur** (la classe qui reçoit les requêtes), la **validation** déclarative (des règles écrites sous forme d'annotations) et un format d'erreur standard.

## Comment ça marche

### Le trajet d'une requête

```
Client ──HTTP──► Contrôleur ──────────► Service ──► Stockage
                  1. choisit la méthode    (règles métier)
                  2. JSON vers objet Java
                  3. valide l'objet
                        │ invalide
                        ▼
                  Gestionnaire d'erreurs ──► réponse 400
```

Le contrôleur reste mince : il traduit HTTP en appels Java et inversement. Les règles métier vivent dans le service. La conversion entre JSON et objets Java (la **désérialisation** dans un sens, la **sérialisation** dans l'autre) est assurée par la bibliothèque Jackson.

### Verbes et codes à connaître

| Intention | Verbe et URL | Réponse habituelle |
|---|---|---|
| Lister | `GET /api/livres` | 200 |
| Lire un élément | `GET /api/livres/7` | 200, ou 404 s'il n'existe pas |
| Créer | `POST /api/livres` | 201, avec l'en-tête `Location` |
| Données refusées | (toute écriture) | 400 |

### Les annotations essentielles

- `@RestController` : la classe est un contrôleur dont les valeurs retournées sont écrites dans le corps de la réponse.
- `@RequestMapping("/api/livres")` : préfixe commun à toutes les méthodes de la classe.
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping` : raccourcis, un par verbe HTTP.
- `@PathVariable` : récupère un morceau de l'URL.
- `@RequestBody` : convertit le corps JSON en objet Java.
- `@Valid` : demande de vérifier les contraintes de cet objet.

## Mise en place pas à pas

Versions de référence au moment de la rédaction : **Spring Boot 4.2.0** (annoncé le 19 novembre 2026), qui demande **Java 17 minimum** (compatible jusqu'à Java 27), **Spring Framework 7.1.0 ou plus**, et Maven 3.6.3 ou plus (ou Gradle 8.14 et suivants, ou 9.x).

### Étape 1 : les dépendances

Un **starter** est un paquet de dépendances prêt à l'emploi. Avec Maven, dans un projet qui hérite du parent Spring Boot (les versions sont alors gérées pour vous) :

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc-test</artifactId>
    <scope>test</scope>
</dependency>
```

Attention aux anciens tutoriels : ils utilisent `spring-boot-starter-web`, alors que depuis Spring Boot 4 le starter dédié à Spring MVC s'appelle `spring-boot-starter-webmvc`. Le starter de validation apporte Hibernate Validator, une implémentation du standard Jakarta Validation.

### Étape 2 : les objets d'entrée et de sortie

On définit un **DTO** (*Data Transfer Object*), un objet qui ne sert qu'à transporter des données à travers l'API. Les `record` Java conviennent parfaitement.

```java
public record CreationLivreRequest(
        @NotBlank(message = "Le titre est obligatoire")
        @Size(max = 200, message = "200 caractères maximum")
        String titre,

        @NotBlank(message = "L'auteur est obligatoire")
        String auteur,

        @NotNull(message = "Le nombre de pages est obligatoire")
        @Positive(message = "Le nombre de pages doit être positif")
        Integer pages
) {}

public record LivreResponse(long id, String titre, String auteur, int pages) {}
```

Notez que la demande ne contient pas d'`id` : c'est le serveur qui le choisit, pas le client.

Les contraintes ne se valent pas :

| Contrainte | Ce qu'elle exige |
|---|---|
| `@NotNull` | une valeur différente de `null` |
| `@NotEmpty` | ni `null`, ni vide |
| `@NotBlank` | un texte avec au moins un caractère autre qu'une espace |
| `@Size` | une taille comprise entre deux bornes |
| `@Positive` | un nombre strictement positif (zéro est refusé) |
| `@Email` | une adresse e-mail bien formée |

Subtilité importante : pour `@Size`, une valeur `null` est considérée comme **valide**. Pour rendre un champ obligatoire, ajoutez donc `@NotNull` ou `@NotBlank`.

### Étape 3 : le service

Pour rester concentré sur le web, on stocke en mémoire (la base de données viendra avec Spring Data JPA).

```java
@Service
public class LivreService {

    private final Map<Long, LivreResponse> livres = new ConcurrentHashMap<>();
    private final AtomicLong sequence = new AtomicLong();

    public LivreResponse creer(CreationLivreRequest demande) {
        long id = sequence.incrementAndGet();
        var livre = new LivreResponse(
                id, demande.titre(), demande.auteur(), demande.pages());
        livres.put(id, livre);
        return livre;
    }

    public LivreResponse trouver(long id) {
        var livre = livres.get(id);
        if (livre == null) {
            throw new LivreIntrouvableException(id);
        }
        return livre;
    }

    public List<LivreResponse> lister() {
        return List.copyOf(livres.values());
    }
}
```

```java
public class LivreIntrouvableException extends RuntimeException {
    public LivreIntrouvableException(long id) {
        super("Aucun livre avec l'identifiant " + id);
    }
}
```

### Étape 4 : le contrôleur

```java
@RestController
@RequestMapping("/api/livres")
public class LivreController {

    private final LivreService service;

    public LivreController(LivreService service) {
        this.service = service;
    }

    @GetMapping
    public List<LivreResponse> lister() {
        return service.lister();
    }

    @GetMapping("/{id}")
    public LivreResponse lire(@PathVariable @Positive long id) {
        return service.trouver(id);
    }

    @PostMapping
    public ResponseEntity<LivreResponse> creer(
            @Valid @RequestBody CreationLivreRequest demande) {
        LivreResponse livre = service.creer(demande);
        URI emplacement = URI.create("/api/livres/" + livre.id());
        return ResponseEntity.created(emplacement).body(livre);
    }
}
```

`ResponseEntity` permet de choisir le statut et les en-têtes : ici `created` produit un statut 201 et l'en-tête `Location`.

Deux mécanismes de validation cohabitent, et ils ne lèvent pas la même exception :

- `@Valid` sur un `@RequestBody` valide l'objet reçu. En cas d'échec : `MethodArgumentNotValidException`.
- Une contrainte posée directement sur un paramètre (le `@Positive` sur `id`) déclenche la **validation de méthode** intégrée à Spring MVC. En cas d'échec : `HandlerMethodValidationException`.

Si une même méthode porte les deux, c'est la seconde exception qu'il faut attendre. Pour profiter du mécanisme intégré, ne mettez pas `@Validated` sur la classe du contrôleur.

### Étape 5 : des erreurs exploitables

La **RFC 9457** (juillet 2023, elle remplace la RFC 7807) définit un format standard pour décrire une erreur HTTP, avec les champs `type`, `title`, `status`, `detail` et `instance`, et le type de contenu `application/problem+json`. Spring le représente avec la classe `ProblemDetail`.

Si vous n'avez rien à personnaliser, la propriété `spring.mvc.problemdetails.enabled=true` active ce format pour les erreurs de Spring MVC. Ici, on veut en plus lister les champs fautifs. On écrit donc une classe `@RestControllerAdvice`, qui intercepte les exceptions de plusieurs contrôleurs, et on la fait hériter de `ResponseEntityExceptionHandler` :

```java
@RestControllerAdvice
public class GestionErreurs extends ResponseEntityExceptionHandler {

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {
        Map<String, String> erreurs = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(e ->
                erreurs.putIfAbsent(e.getField(), e.getDefaultMessage()));

        ProblemDetail probleme = ex.getBody();
        probleme.setProperty("erreurs", erreurs);
        return handleExceptionInternal(ex, probleme, headers, status, request);
    }

    @ExceptionHandler(LivreIntrouvableException.class)
    ProblemDetail livreIntrouvable(LivreIntrouvableException ex) {
        ProblemDetail probleme = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND, ex.getMessage());
        probleme.setTitle("Livre introuvable");
        return probleme;
    }
}
```

`setProperty` ajoute un champ personnalisé, qu'avec Jackson on retrouve au premier niveau du JSON.

### Étape 6 : essayer

Lancez l'application (`./mvnw spring-boot:run`), puis envoyez une demande invalide :

```bash
curl -i -X POST http://localhost:8080/api/livres \
  -H "Content-Type: application/json" \
  -d '{"titre": "", "auteur": "Camara Laye", "pages": -3}'
```

Vous devez obtenir un statut 400 et un corps de cette forme (extrait) :

```json
{
  "title": "Bad Request",
  "status": 400,
  "erreurs": {
    "titre": "Le titre est obligatoire",
    "pages": "Le nombre de pages doit être positif"
  }
}
```

Le front-end peut alors afficher chaque message sous le bon champ du formulaire.

### Étape 7 : un test du contrôleur

`@WebMvcTest` charge uniquement la couche web : les contrôleurs et les `@ControllerAdvice`, mais pas vos services. On remplace donc le service par un **mock** (une doublure) avec `@MockitoBean`. `MockMvcTester` simule des requêtes sans démarrer de serveur.

```java
@WebMvcTest(LivreController.class)
class LivreControllerTest {

    @Autowired
    private MockMvcTester mvc;

    @MockitoBean
    private LivreService service;

    @Test
    void refuseUnTitreVide() {
        assertThat(mvc.post().uri("/api/livres")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                        {"titre": "", "auteur": "Camara Laye", "pages": 224}
                        """))
                .hasStatus(HttpStatus.BAD_REQUEST);

        verifyNoInteractions(service);
    }
}
```

La dernière ligne vérifie l'essentiel : la donnée invalide n'a jamais atteint le métier.

## Bonnes pratiques et pièges courants

- **Oublier `@Valid`.** Les contraintes sont bien écrites dans le `record`, mais rien ne demande de les vérifier sur le corps de la requête. C'est le premier réflexe de débogage.
- **Objets imbriqués.** Si un DTO contient un autre objet (une adresse dans un client), annotez ce champ avec `@Valid` pour que ses contraintes soient vérifiées aussi.
- **Ne pas exposer vos entités.** Recevoir directement l'objet de base de données permet au client de remplir des champs qu'il ne devrait pas toucher (un rôle, un identifiant), et couple votre API à votre schéma.
- **Format et métier sont deux choses.** « Le titre n'est pas vide » se vérifie par annotation. « Ce livre n'existe pas déjà » dépend des données : cela se vérifie dans le service.
- **Valider aussi hors du web.** Sur un service, la validation de méthode exige `@Validated` sur la classe.
- **Les bons statuts.** Évitez de répondre 200 avec un message d'erreur dans le corps : le client ne saurait pas que l'opération a échoué sans lire le texte.
- **Ne rien divulguer.** Les messages d'erreur destinés au client ne doivent contenir ni trace d'exécution, ni requête SQL, ni détail interne.
- **Dépréciations en 4.2.** Cette version déprécie le support de `RestTemplate` et `TestRestTemplate` au profit de `RestClient` et `RestTestClient`. Dans du code neuf, partez sur les seconds.

## En entretien

- **« Comment validez-vous les données d'une API Spring Boot ? »** « J'utilise des DTO annotés avec Jakarta Validation et `@Valid` sur le `@RequestBody`. Les erreurs sont centralisées dans un `@RestControllerAdvice` qui renvoie un `ProblemDetail`. Les règles qui dépendent des données restent dans le service. »
- **« Pourquoi ne pas se contenter de la validation côté front-end ? »** « Elle améliore l'expérience utilisateur, mais n'importe qui peut appeler l'API directement. La validation côté serveur est la seule sur laquelle compter. »
- **« Pourquoi un DTO plutôt que l'entité ? »** « Pour maîtriser exactement ce que le client peut envoyer et recevoir, et pouvoir faire évoluer la base sans casser le contrat de l'API. »

## Mini-exercice (15 minutes)

1. Créez le projet avec les trois starters et recopiez les classes ci-dessus.
2. Avec `curl`, créez un livre valide et vérifiez le statut 201 et l'en-tête `Location`. Appelez ensuite l'URL indiquée.
3. Demandez `/api/livres/999` puis `/api/livres/-1` et comparez les deux réponses (404 puis 400).
4. Retirez `@Valid`, renvoyez un titre vide et observez ce qui se passe. Remettez-le.
5. Ajoutez la route `DELETE /api/livres/{id}` qui répond 204 (succès sans contenu) avec `ResponseEntity.noContent().build()`, et 404 si le livre n'existe pas.
6. Bonus : écrivez un test qui vérifie que `/api/livres/{id}` répond 404 quand le mock du service lève `LivreIntrouvableException`.

## Sources

- [Annonce de Spring Boot 4.2.0, blog Spring](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/)
- [System Requirements, documentation Spring Boot](https://docs.spring.io/spring-boot/system-requirements.html)
- [Spring Boot 4.0 Migration Guide, wiki du projet](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Servlet Web Applications, documentation Spring Boot](https://docs.spring.io/spring-boot/reference/web/servlet.html)
- [Validation, documentation Spring Boot](https://docs.spring.io/spring-boot/reference/io/validation.html)
- [Testing Spring Boot Applications, documentation Spring Boot](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)
- [Mapping Requests, documentation Spring Framework](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)
- [Validation dans Spring MVC, documentation Spring Framework](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html)
- [Error Responses, documentation Spring Framework](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
- [ResponseEntityExceptionHandler, API Spring Framework](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.html)
- [ResponseEntity, API Spring Framework](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
- [MockMvcTester, API Spring Framework](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/test/web/servlet/assertj/MockMvcTester.html)
- [Contraintes Jakarta Validation, API Jakarta EE 11](https://jakarta.ee/specifications/webprofile/11/apidocs/jakarta/validation/constraints/package-summary)
- [Contrainte @Size, Jakarta Validation 3.1](https://jakarta.ee/specifications/bean-validation/3.1/apidocs/jakarta/validation/constraints/size)
- [RFC 9457, Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457)
