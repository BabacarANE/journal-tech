---
title: Spring Security, les bases : qui peut appeler votre API ?
date: 2026-12-14
track: frameworks
topic: spring-security-bases
level: intermédiaire
reading: 10
summary: Votre API accepte aujourd'hui les demandes de n'importe qui. Découvrez la chaîne de filtres de Spring Security, protégez vos routes par rôle, hachez les mots de passe et vérifiez le tout avec des tests.
---

## Pourquoi c'est important

L'API de livres des leçons précédentes valide ses données et les enregistre en base. Mais n'importe qui peut l'appeler : un inconnu peut ajouter des livres, ou les supprimer si vous avez écrit la route `DELETE` en exercice. Dans l'édition 2025 de l'OWASP Top 10 (voir la leçon du 20 novembre), le contrôle d'accès défaillant occupe la première place.

Sécuriser une application, c'est répondre à deux questions, dans cet ordre :

- **Authentification** : qui êtes-vous ? (un mot de passe, un cookie de session, un jeton)
- **Autorisation** : avez-vous le droit de faire cela ? (un rôle, une permission)

**Spring Security** est le module de l'écosystème Spring qui traite ces deux questions, et ajoute des protections contre des attaques web courantes.

## Comment ça marche

### Une chaîne de filtres devant vos contrôleurs

Un **filtre** est un composant qui voit passer chaque requête HTTP avant qu'elle n'atteigne votre code, et qui peut l'arrêter. Spring Security en aligne plusieurs, dans un ordre précis : c'est la `SecurityFilterChain`.

```
Requête
   │
   ▼
[CSRF] ──► [Authentification] ──► ... ──► [Autorisation] ──► Contrôleur
            qui êtes-vous ?                avez-vous le droit ?
               │ échec                        │ refus
               ▼                              ▼
              401                         401 ou 403
```

Une requête arrêtée par un filtre n'entre jamais dans votre contrôleur. Les deux codes à connaître :

| Code | Signification | Exemple |
|---|---|---|
| 401 | Je ne sais pas qui vous êtes | aucun identifiant, ou mot de passe faux |
| 403 | Je sais qui vous êtes, mais c'est interdit | une lectrice tente de supprimer un livre |

### Ce que fait Spring Boot sans rien configurer

Dès que Spring Security est sur le **classpath** (la liste des bibliothèques chargées par l'application), Spring Boot protège **toutes** les routes. Il crée un utilisateur `user` avec un mot de passe aléatoire affiché dans la console :

```
Using generated security password: 78fa095d-3f4c-48b1-ad50-e24c31d5cf35
```

Ce mot de passe change à chaque démarrage et sert uniquement au développement. Selon ce que le client dit accepter (l'en-tête `Accept`), l'application propose un formulaire de connexion (navigateur) ou l'authentification **HTTP Basic** (autre client), où l'identifiant et le mot de passe voyagent dans un en-tête de la requête.

## Mise en place pas à pas

Versions de référence au moment de la rédaction : **Spring Boot 4.2.0**, qui gère **Spring Security 7.2.0**, avec Java 17 minimum.

### Étape 1 : les dépendances

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

Redémarrez et lancez `curl -i http://localhost:8080/api/livres` : la route, jusque-là ouverte, répond maintenant 401. Avec `curl -u user:MOT_DE_PASSE_AFFICHÉ`, elle répond de nouveau.

### Étape 2 : écrire vos règles d'accès

La règle voulue : tout le monde lit le catalogue, seuls les administrateurs le modifient.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(regles -> regles
                .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
                .requestMatchers(HttpMethod.GET, "/api/livres/**").permitAll()
                .requestMatchers(HttpMethod.POST, "/api/livres").hasRole("ADMIN")
                .requestMatchers(HttpMethod.DELETE, "/api/livres/**").hasRole("ADMIN")
                .anyRequest().denyAll())
            .httpBasic(Customizer.withDefaults())
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            // Désactivé uniquement parce qu'aucun navigateur n'appelle cette API
            .csrf(csrf -> csrf.disable());
        return http.build();
    }
}
```

Attention à l'import : `DispatcherType` vient du paquet `jakarta.servlet`. Lecture ligne par ligne :

- Les règles sont évaluées **dans l'ordre**, et la **première qui correspond** l'emporte. Le cas général `anyRequest()` vient donc en dernier.
- `/api/livres/**` couvre `/api/livres` et tout ce qui se trouve en dessous.
- `hasRole("ADMIN")` exige en réalité l'autorité `ROLE_ADMIN` : le préfixe `ROLE_` est ajouté pour vous.
- `denyAll()` refuse tout ce qui n'est pas prévu. C'est le **refus par défaut** : une route oubliée reste fermée au lieu d'être ouverte.
- La première règle laisse passer le transfert interne vers la page d'erreur, que Spring Security contrôle aussi par défaut.
- `STATELESS` : aucune session n'est créée, le client s'authentifie à chaque requête.

### Étape 3 : déclarer des utilisateurs

Un `UserDetailsService` répond à la question « qui est cet identifiant, quel est son mot de passe haché et quels sont ses rôles ? ». Pour apprendre, une version en mémoire suffit. Ajoutez ces deux méthodes à `SecurityConfig` :

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

@Bean
UserDetailsService utilisateurs(
        PasswordEncoder encoder,
        @Value("${ADMIN_PASSWORD}") String motDePasseAdmin,
        @Value("${LECTEUR_PASSWORD}") String motDePasseLecteur) {
    UserDetails lecteur = User.builder()
            .username("lecteur")
            .password(encoder.encode(motDePasseLecteur))
            .roles("USER")
            .build();
    UserDetails admin = User.builder()
            .username("admin")
            .password(encoder.encode(motDePasseAdmin))
            .roles("USER", "ADMIN")
            .build();
    return new InMemoryUserDetailsManager(lecteur, admin);
}
```

Les mots de passe viennent de **variables d'environnement** : rien de secret n'entre dans Git. Dans une vraie application, les utilisateurs seraient lus en base par votre propre `UserDetailsService`, et seul le mot de passe haché y serait stocké.

**Hacher** un mot de passe, c'est le transformer à sens unique : on peut vérifier une saisie, pas retrouver l'original. L'encodeur ci-dessus utilise **bcrypt**, volontairement lent pour freiner les essais en masse, et préfixe le résultat par `{bcrypt}`. Ce préfixe permet de changer d'algorithme plus tard sans invalider les anciens comptes. Pour un projet neuf, l'OWASP recommande en premier choix **Argon2id**, et réserve bcrypt aux systèmes existants : à connaître même si le défaut de Spring reste courant.

### Étape 4 : essayer

```bash
export ADMIN_PASSWORD='a-choisir' LECTEUR_PASSWORD='un-autre'
./mvnw spring-boot:run
```

Dans un second terminal (avec `-u nom`, `curl` demande le mot de passe) :

```bash
curl -i http://localhost:8080/api/livres                      # 200, public
curl -i -X DELETE http://localhost:8080/api/livres/1          # 401
curl -i -u lecteur -X DELETE http://localhost:8080/api/livres/1   # 403
curl -i -u admin -X DELETE http://localhost:8080/api/livres/1     # autorisé
```

La dernière requête atteint le contrôleur : la réponse (204 ou 404) dépend alors de votre code. Sans la route `DELETE`, vous obtiendrez 405 (méthode non prise en charge), mais ni 401 ni 403.

### Étape 5 : tester les règles

Une règle de sécurité non testée finit par être cassée sans que personne le voie. `@WithMockUser` simule un utilisateur déjà authentifié (nommé `user`, rôle `USER` par défaut), sans mot de passe à envoyer.

```java
@WebMvcTest(LivreController.class)
@Import(SecurityConfig.class)
@TestPropertySource(properties = {
        "ADMIN_PASSWORD=test-admin", "LECTEUR_PASSWORD=test-lecteur"})
class LivreSecuriteTest {

    @Autowired
    private MockMvcTester mvc;

    @MockitoBean
    private LivreService service;

    @Test
    void lecturePublique() {
        assertThat(mvc.get().uri("/api/livres")).hasStatusOk();
    }

    @Test
    void anonymeNePeutPasSupprimer() {
        assertThat(mvc.delete().uri("/api/livres/1"))
                .hasStatus(HttpStatus.UNAUTHORIZED);
    }

    @Test
    @WithMockUser(roles = "USER")
    void unSimpleUtilisateurNonPlus() {
        assertThat(mvc.delete().uri("/api/livres/1"))
                .hasStatus(HttpStatus.FORBIDDEN);
        verifyNoInteractions(service);
    }
}
```

`@Import` est nécessaire : la tranche de test web ne charge pas une classe `@Configuration` qui ne contient que des méthodes `@Bean`. Vos anciens tests qui envoient un `POST` vont désormais échouer, ce qui est normal : ajoutez-leur ce même `@Import`, les propriétés et `@WithMockUser(roles = "ADMIN")`.

### Étape 6 : une seconde barrière sur les méthodes

Les règles précédentes portent sur des URL. Vous pouvez aussi protéger une **méthode** du service, quel que soit le chemin qui y mène. Ajoutez `@EnableMethodSecurity` sur `SecurityConfig` (le starter ne l'active pas tout seul), puis :

```java
@PreAuthorize("hasRole('ADMIN')")
public void supprimer(long id) {
    // ...
}
```

Gardez les deux niveaux : une méthode sans annotation n'est pas protégée par ce mécanisme, d'où l'intérêt de la règle générale sur les URL.

## Bonnes pratiques et pièges courants

- **Désactiver CSRF sans réfléchir.** Une attaque **CSRF** (*Cross-Site Request Forgery*) pousse le navigateur d'une personne connectée à envoyer une requête qu'elle n'a pas voulue. Le navigateur joint automatiquement les cookies de session, mais aussi les identifiants HTTP Basic qu'il a retenus : « sans état » ne veut donc pas dire « à l'abri ». Spring Security active la protection par défaut pour les méthodes qui modifient des données, comme `POST`. Sa documentation conseille de la garder dès qu'un navigateur peut émettre la requête. Pour une application React ou Vue.js qui s'authentifie par cookie, voyez `csrf.spa()`.
- **HTTP Basic sans HTTPS.** L'encodage utilisé n'est pas un chiffrement : sans TLS, le mot de passe circule pratiquement en clair.
- **Identifiants faux sur une route publique.** Une requête qui envoie un mauvais mot de passe est rejetée en 401, même si la route était ouverte à tous.
- **Codes trompeurs.** Sans la règle sur `DispatcherType.ERROR`, la page d'erreur est soumise à vos règles, et un refus ou une erreur peut arriver au client sous un autre code, souvent 401.
- **`User.withDefaultPasswordEncoder()`.** Réservé aux démonstrations : le mot de passe reste en clair dans le code.
- **Anciens tutoriels.** `WebSecurityConfigurerAdapter` est déprécié depuis la version 5.7, et la version 7 supprime l'enchaînement avec `.and()` : utilisez un bean `SecurityFilterChain` et la syntaxe à lambdas.
- **Plusieurs chaînes.** Avec plusieurs beans `SecurityFilterChain` (`@Order` et `securityMatcher`), seule la **première** qui correspond à la requête s'applique.
- **Déboguer.** La réponse n'explique volontairement pas le refus. En local, ajoutez `logging.level.org.springframework.security=TRACE`, puis retirez-le.
- **Rester à jour.** Une bibliothèque de sécurité a aussi ses failles : l'avis CVE-2026-59273 (novembre 2026) touchait notamment les versions 7.1.0 à 7.1.2, avec un correctif public en 7.1.3 (la 7.2.0 utilisée ici n'y figure pas). Suivez la page des avis de sécurité Spring.
- **Rôle n'est pas propriété.** « Être `USER` » ne dit pas si cette commande est la vôtre. Vérifiez aussi que la ressource appartient à l'utilisateur connecté.

## En entretien

- **« Quelle différence entre 401 et 403 ? »** « 401 : le serveur ne sait pas qui je suis, je dois m'authentifier. 403 : il me reconnaît, mais je n'ai pas le droit. »
- **« Comment Spring Security protège-t-il une API ? »** « Avec une chaîne de filtres placée avant les contrôleurs. Je déclare un bean `SecurityFilterChain` avec mes règles d'accès, je termine par un refus par défaut, et je teste les cas anonyme, mauvais rôle et bon rôle. »
- **« Quand peut-on désactiver CSRF ? »** « Quand aucun navigateur n'appelle l'API, par exemple entre deux serveurs. Si les identifiants sont envoyés automatiquement par le navigateur, je garde la protection. »

## Mini-exercice (15 minutes)

1. Ajoutez les dépendances et `SecurityConfig` à votre projet, puis rejouez les quatre commandes `curl`.
2. Ajoutez un test qui vérifie qu'un `@WithMockUser(roles = "USER")` reçoit 403 sur un `POST /api/livres` valide.
3. Ajoutez la route `PUT /api/livres/{id}` sans toucher aux règles. Que répond-elle à un administrateur, et pourquoi ? Autorisez-la ensuite.
4. Retirez la ligne `csrf`, relancez le `DELETE` en administrateur et notez le code obtenu. Remettez la ligne.
5. Bonus : remplacez les règles sur les URL de suppression par `@PreAuthorize` sur le service (en gardant `authenticated()` sur la route) et écrivez un test avec `@SpringBootTest` et `@AutoConfigureMockMvc`.

## Sources

- [Spring Security et Spring Boot, documentation Spring Boot](https://docs.spring.io/spring-boot/reference/web/spring-security.html)
- [Managed Dependency Coordinates, documentation Spring Boot 4.2](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)
- [Architecture servlet, documentation Spring Security 7.2](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Authorize HttpServletRequests, documentation Spring Security](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [HTTP Basic, documentation Spring Security](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/basic.html)
- [Session Management, documentation Spring Security](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html)
- [Utilisateurs en mémoire, documentation Spring Security](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/in-memory.html)
- [Password Storage, documentation Spring Security](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Method Security, documentation Spring Security](https://docs.spring.io/spring-security/reference/7.0/servlet/authorization/method-security.html)
- [CSRF, principes, documentation Spring Security](https://docs.spring.io/spring-security/reference/features/exploits/csrf.html)
- [CSRF, applications servlet, documentation Spring Security](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
- [Tests MockMvc avec un utilisateur, documentation Spring Security](https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/authentication.html)
- [Tester les applications, guide Spring Boot 4.2](https://docs.spring.io/spring-boot/4.2/how-to/testing.html)
- [Configuration Migrations vers la version 7, documentation Spring Security](https://docs.spring.io/spring-security/reference/6.5-SNAPSHOT/migration-7/configuration.html)
- [Spring Security without the WebSecurityConfigurerAdapter, blog Spring](https://spring.io/blog/2022/02/21/spring-security-without-the-websecurityconfigureradapter/)
- [Avis de sécurité CVE-2026-59273](https://spring.io/security/cve-2026-59273/)
- [Password Storage Cheat Sheet, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [RFC 7617, authentification HTTP Basic](https://rfc-editor.org/rfc/rfc7617)
