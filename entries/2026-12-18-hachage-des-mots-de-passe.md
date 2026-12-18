---
title: "Hachage des mots de passe : Argon2id, sel, poivre et migration"
date: 2026-12-18
track: cybersecurite
topic: hachage-des-mots-de-passe
level: intermédiaire
reading: 10
summary: Pourquoi SHA-256 ne suffit pas pour stocker des mots de passe, ce qu'apportent le sel, le poivre et les algorithmes « lents » comme Argon2id, et comment migrer une base existante sans forcer tout le monde à changer de mot de passe.
---

## Pourquoi c'est important

Une base de données finit tôt ou tard par fuiter : injection SQL, sauvegarde mal protégée, prestataire compromis. La question n'est donc pas seulement « comment empêcher la fuite ? » mais « que reste-t-il d'exploitable quand elle a eu lieu ? ». Pour les mots de passe, la réponse dépend entièrement de la façon dont on les a stockés :

- **En clair** : l'attaquant lit directement les identifiants. Et comme beaucoup de gens réutilisent leur mot de passe, la fuite se propage à d'autres services.
- **Chiffrés** : il suffit de trouver la clé, qui est souvent stockée près de la base. Un mot de passe n'a d'ailleurs pas besoin d'être récupérable, seulement vérifiable.
- **Hachés correctement** : l'attaquant doit deviner les mots de passe un par un, et chaque essai lui coûte du temps et de la mémoire.

Cette leçon porte sur le troisième cas. Elle se rattache à la catégorie « Cryptographic Failures » de l'OWASP Top 10 et à celle des défaillances d'authentification vues dans la leçon du 11/12.

## Comment ça marche

Une **fonction de hachage** transforme une donnée de taille quelconque en une empreinte de taille fixe. Elle est à sens unique : à partir de l'empreinte, on ne peut pas retrouver la donnée autrement qu'en essayant. À la connexion, on hache la saisie et on compare à l'empreinte stockée.

Le piège : SHA-256 ou MD5 sont conçus pour être **rapides**. C'est parfait pour vérifier l'intégrité d'un fichier, désastreux pour des mots de passe. La fiche OWASP sur le stockage des mots de passe le dit clairement : une fonction rapide permet à l'attaquant de tester un nombre énorme de candidats par seconde, notamment sur carte graphique. Un mot de passe humain (peu aléatoire) tombe vite.

Trois ingrédients corrigent le problème.

**1. Le sel (*salt*).** Une valeur aléatoire, unique par mot de passe, mélangée au mot de passe avant le hachage et stockée en clair à côté de l'empreinte. Il n'est pas secret. Il sert à :

- empêcher les **tables arc-en-ciel** (empreintes précalculées de mots de passe courants) ;
- forcer l'attaquant à casser chaque empreinte séparément ;
- masquer le fait que deux utilisateurs ont le même mot de passe.

**2. Le facteur de coût (*work factor*).** L'algorithme est volontairement lent et réglable : nombre d'itérations, et pour les algorithmes récents, quantité de **mémoire** nécessaire. Un algorithme dit **memory-hard** (gourmand en mémoire) limite le gain des GPU et des circuits dédiés, puisque la mémoire coûte cher à paralléliser. OWASP recommande de viser un temps de vérification inférieur à une seconde sur votre serveur, et de le réévaluer quand le matériel évolue.

**3. Le poivre (*pepper*).** Un secret **commun** à tous les mots de passe, conservé **hors de la base** (coffre de secrets, HSM). Si seule la base fuite, l'attaquant n'a pas le poivre. C'est une défense en profondeur, jamais un substitut à un bon algorithme. Si le poivre est compromis, il faut le changer et faire réinitialiser les mots de passe concernés.

### Quel algorithme choisir ?

| Algorithme | Statut dans la fiche OWASP | Remarque |
|---|---|---|
| **Argon2id** | Premier choix | Memory-hard, standardisé dans la RFC 9106 (septembre 2021) |
| scrypt | Si Argon2id n'est pas disponible | Memory-hard aussi |
| bcrypt | Pour les systèmes existants | Limité à 72 octets de mot de passe |
| PBKDF2 | Si la conformité FIPS-140 l'impose | Pas memory-hard, il faut beaucoup d'itérations |

**Argon2** a remporté le concours *Password Hashing Competition* en 2015. Il existe en trois variantes : Argon2d (accès mémoire dépendant des données), Argon2i (indépendant des données) et **Argon2id**, qui combine les deux. La RFC 9106 impose Argon2id comme variante principale, et c'est celle qu'il faut retenir.

Côté paramètres, la fiche OWASP donne un **minimum** de 19 MiB de mémoire, 2 itérations et 1 voie de parallélisme, avec d'autres combinaisons équivalentes (par exemple 46 MiB et 1 itération). La RFC 9106 propose, elle, des jeux plus généreux : 2 GiB avec 1 itération, ou 64 MiB avec 3 itérations pour les environnements contraints. Ce sont des points de départ : on mesure sur son propre serveur.

Pour **bcrypt**, OWASP indique un facteur de travail d'au moins 10 et rappelle la limite de 72 octets. Pour **PBKDF2** avec HMAC-SHA256, la fiche mentionne 600 000 itérations.

### Ce que dit la norme sur les mots de passe eux-mêmes

La version 4 du guide NIST SP 800-63B, publiée en version finale le 31 juillet 2025, donne des règles côté serveur qui surprennent parfois :

- longueur minimale de **15 caractères** pour un mot de passe utilisé seul, 8 s'il ne sert que de second facteur ;
- accepter au moins 64 caractères ;
- **ne pas imposer de règles de composition** (« une majuscule, un chiffre, un symbole ») ;
- **ne pas imposer de changement périodique**, sauf soupçon de compromission ;
- comparer les nouveaux mots de passe à une **liste de mots de passe courants ou déjà compromis** ;
- accepter les gestionnaires de mots de passe et l'autoremplissage ;
- stocker un mot de passe salé (au moins 32 bits de sel) et haché avec un schéma adapté.

## Mise en place pas à pas

### Python avec argon2-cffi (version 25.1.0)

```bash
pip install argon2-cffi
```

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError, InvalidHashError

ph = PasswordHasher()  # Argon2id, paramètres par défaut de la bibliothèque

def enregistrer(mot_de_passe: str) -> str:
    return ph.hash(mot_de_passe)  # sel aléatoire généré automatiquement

def connecter(hash_stocke: str, saisie: str):
    try:
        ph.verify(hash_stocke, saisie)
    except (VerifyMismatchError, InvalidHashError):
        return False, None
    # Les paramètres ont-ils changé depuis la création du hash ?
    nouveau = ph.hash(saisie) if ph.check_needs_rehash(hash_stocke) else None
    return True, nouveau  # si nouveau n'est pas None : à enregistrer en base
```

Le résultat ressemble à ceci (j'ai exécuté ce code avec la version 25.1.0) :

```text
$argon2id$v=19$m=65536,t=3,p=4$gvpaJsAT8Wl3JkwJLg3MTQ$KKxE66I+0J2Tr3i14v1Z6UIrSM+jtZuoY6w4xZzMKBA
```

Ce texte au **format PHC** contient tout : l'algorithme (`argon2id`), la version, les paramètres (`m` mémoire en Kio, `t` itérations, `p` parallélisme), le sel et l'empreinte. Une seule colonne en base suffit, et on peut changer les paramètres plus tard : chaque hash porte les siens. Les valeurs par défaut de la bibliothèque (64 Mio, 3 itérations, 4 voies) correspondent au second profil recommandé par la RFC 9106.

### Django

Django utilise PBKDF2-SHA256 par défaut. Pour passer à Argon2 :

```bash
python -m pip install "django[argon2]"
```

```python
# settings.py : le premier de la liste sert pour les nouveaux hashes
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2SHA1PasswordHasher",
    "django.contrib.auth.hashers.BCryptSHA256PasswordHasher",
    "django.contrib.auth.hashers.ScryptPasswordHasher",
]
```

À chaque connexion réussie, Django ré-encode le mot de passe avec le premier hasher de la liste. Ne retirez pas les anciens : les comptes qui les utilisent ne pourraient plus se connecter.

### Spring Security (7.2)

Spring recommande le `DelegatingPasswordEncoder`. Il préfixe chaque hash par un identifiant `{id}` qui indique l'algorithme, ce qui permet de mélanger anciens et nouveaux formats :

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

Pour imposer Argon2 aux nouveaux mots de passe tout en acceptant les anciens, on construit l'encodeur à la main (Argon2 demande la bibliothèque BouncyCastle) :

```java
@Bean
PasswordEncoder passwordEncoder() {
    Map<String, PasswordEncoder> encoders = new HashMap<>();
    encoders.put("argon2", Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8());
    encoders.put("bcrypt", new BCryptPasswordEncoder());
    return new DelegatingPasswordEncoder("argon2", encoders);
}
```

Un ancien hash bcrypt sans préfixe (`$2a$10$...`) se migre en ajoutant `{bcrypt}` devant. La documentation précise qu'un identifiant inconnu provoque une `IllegalArgumentException` lors de la comparaison.

## Bonnes pratiques et pièges courants

- **Ne jamais inventer sa cryptographie.** Utilisez la bibliothèque du framework ; elle gère le sel et la comparaison.
- **Ne pas écrire `sha256(mot_de_passe + sel)` soi-même.** C'est trop rapide, même salé.
- **Ne pas pré-hacher avant bcrypt sans précaution.** OWASP décrit l'attaque par *password shucking* : si un autre site a fuité des empreintes SHA-512 de ces mêmes mots de passe, l'attaquant peut les tester contre vos hashes bcrypt et se ramener à casser SHA-512. Si vous devez pré-hacher, faites-le avec un HMAC dont la clé (le poivre) est hors base.
- **Régler le coût sans se tirer une balle dans le pied.** Un coût trop élevé facilite un déni de service : mille tentatives de connexion simultanées épuisent le CPU ou la mémoire. Associez le hachage à une limitation du nombre de tentatives.
- **Stocker l'algorithme et les paramètres avec le hash** (format PHC ou préfixe `{id}`) pour pouvoir évoluer.
- **Migrer au fil des connexions.** À chaque connexion réussie, vous avez le mot de passe en clair en mémoire : c'est le moment de re-hacher avec le nouvel algorithme. Pour les comptes inactifs, OWASP suggère d'expirer leurs hashes et d'exiger une réinitialisation. Une autre méthode consiste à envelopper l'ancien hash dans le nouveau (par exemple `bcrypt(md5(mot_de_passe))`) pour protéger tout de suite la base, puis à le remplacer à la prochaine connexion, avec le défaut que cet état intermédiaire est plus faible.
- **Ne rien journaliser** : ni mot de passe, ni hash, dans les logs ou les messages d'erreur.
- **Message d'erreur identique** pour « utilisateur inconnu » et « mauvais mot de passe ».

## En entretien

- **« Comment stockez-vous les mots de passe ? »** « On ne les stocke jamais : on stocke une empreinte produite par un algorithme lent et salé, de préférence Argon2id, via la bibliothèque du framework. Les paramètres et le sel sont encodés dans la chaîne stockée, ce qui permet de monter le coût plus tard. »
- **« Pourquoi pas SHA-256 ? »** « Parce qu'il est conçu pour être rapide. Un attaquant peut tester des milliards de candidats par seconde. Un algorithme de dérivation de mot de passe est volontairement coûteux en temps et en mémoire. »
- **« Que faites-vous si la base utilise encore MD5 ? »** « Je migre au fil des connexions, en gardant l'algorithme dans le format du hash, et j'expire ou fais réinitialiser les comptes qui ne se connectent pas. »

## Mini-exercice (15 minutes)

1. Installez `argon2-cffi` et recopiez la fonction `connecter`.
2. Hachez le même mot de passe deux fois et constatez que les deux résultats diffèrent (le sel est aléatoire), mais que `verify` fonctionne sur les deux.
3. Créez un hash avec `PasswordHasher(time_cost=1, memory_cost=8, parallelism=1)`, puis appelez `check_needs_rehash` avec le `PasswordHasher()` par défaut : vous devez obtenir `True`.
4. Bonus : mesurez avec `time.perf_counter()` le temps d'un `hash`, puis doublez `memory_cost` et comparez.

## Sources

- [OWASP Cheat Sheet Series : Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [RFC 9106 : Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106)
- [NIST SP 800-63B-4 : Digital Identity Guidelines, Authentication and Authenticator Management (juillet 2025)](https://csrc.nist.gov/pubs/sp/800/63/B/4/final) et [texte complet](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63B-4.pdf)
- [Spring Security : Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Django : Password management](https://docs.djangoproject.com/en/stable/topics/auth/passwords/)
- [argon2-cffi : référence de l'API](https://argon2-cffi.readthedocs.io/en/latest/api.html) et [page PyPI](https://pypi.org/project/argon2-cffi)
