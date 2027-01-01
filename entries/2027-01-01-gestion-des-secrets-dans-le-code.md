---
title: "Gestion des secrets dans le code : ne jamais commiter un mot de passe"
date: 2027-01-01
track: cybersecurite
topic: gestion-des-secrets-dans-le-code
level: intermédiaire
reading: 9
summary: Pourquoi un secret commité est un secret perdu, comment séparer configuration et code avec les variables d'environnement, bloquer les fuites avant le push (pre-commit, push protection) et réagir correctement quand une clé a déjà fuité.
---

## Pourquoi c'est important

Un **secret**, en développement, c'est toute information qui donne un pouvoir à celui qui la possède : mot de passe de base de données, clé d'API, jeton d'accès, clé privée SSH, clé de signature des JWT (leçon du 11/12). Si vous écrivez `DB_PASSWORD = "..."` directement dans un fichier, ce secret part avec le code : il se retrouve dans les clones de toute l'équipe, dans les sauvegardes, dans les *forks*, dans les journaux de l'intégration continue, et, si le dépôt est public, dans les mains de n'importe qui.

Le point qui surprend les débutants : **supprimer le secret dans un commit ultérieur ne suffit pas**. Git conserve tout l'historique. Le mot de passe reste lisible dans l'ancien commit, même si le fichier actuel est propre. Un secret qui a été poussé doit donc être considéré comme **compromis**, même s'il n'est resté en ligne que quelques minutes.

Cette leçon prolonge celles sur l'authentification (11/12), le hachage des mots de passe (18/12) et HTTPS (25/12) : ces mécanismes protègent les échanges, mais tout s'effondre si la clé qui les protège traîne dans le dépôt.

## Comment ça marche

### Le principe : séparer la configuration du code

La méthode *Twelve-Factor App* (un ensemble de principes pour construire des applications déployables) propose un test simple : pourriez-vous publier votre code en open source **maintenant**, sans exposer le moindre identifiant ? Si la réponse est non, configuration et code sont mélangés. La configuration, c'est ce qui change d'un déploiement à l'autre (adresse de la base, identifiants des services externes). Elle est fournie à l'application **de l'extérieur**, classiquement par des **variables d'environnement** : des paires nom/valeur portées par le système qui lance le programme.

Les variables d'environnement sont un bon point de départ, pas une fin. Elles se retrouvent parfois dans les journaux de plantage ou dans la description d'un processus. Pour les environnements sérieux, on va plus loin avec un **gestionnaire de secrets** (un coffre centralisé : HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, etc.).

### Les niveaux de maturité

| Niveau | Pratique | Limite |
|---|---|---|
| 0 | Secret écrit en dur dans le code | Fuite garantie, historique pollué |
| 1 | Fichier `.env` local, ignoré par Git | Dépend de la discipline, secrets dispersés |
| 2 | Variables d'environnement injectées au déploiement | Pas d'audit ni de rotation automatique |
| 3 | Coffre centralisé, accès par rôle, rotation, journal d'audit | Demande de l'infrastructure |

L'**OWASP** (fondation qui publie des guides de sécurité applicative) résume l'objectif dans son aide-mémoire sur la gestion des secrets : centraliser le stockage, donner à chaque application uniquement les accès dont elle a besoin (**moindre privilège**), automatiser la **rotation** (changer régulièrement la valeur), préférer des identifiants **éphémères** générés à la demande quand le service le permet, et **journaliser** qui accède à quoi.

## Mise en place pas à pas

### 1. Sortir le secret du code

En Python (lecture depuis l'environnement, échec explicite si la variable manque) :

```python
import os

def lire_secret(nom: str) -> str:
    valeur = os.environ.get(nom)
    if not valeur:
        raise RuntimeError(f"Variable d'environnement manquante : {nom}")
    return valeur

DATABASE_URL = lire_secret("DATABASE_URL")
```

En Spring Boot, la configuration accepte des **placeholders** (`${...}`) résolus depuis l'environnement. Le fichier reste commitable, la valeur non :

```properties
# application.properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
```

Spring Boot sait aussi lire des secrets **montés sous forme de fichiers** (un fichier par secret, comme le fait Docker Swarm dans `/run/secrets/`) grâce à l'import `configtree` :

```properties
spring.config.import=optional:configtree:/run/secrets/
```

Chaque nom de fichier devient une clé de configuration et son contenu, la valeur. Cette fonction est décrite dans la documentation de Spring Boot 4.2 (version consultée pour cette leçon).

### 2. Fichier `.env` local, jamais commité

En développement, on stocke les valeurs dans un fichier `.env` que l'on ajoute au `.gitignore` **avant** le premier commit. On commite à la place un modèle sans valeurs, `.env.example`, qui documente les variables attendues :

```bash
# .gitignore
.env

# .env.example (commité)
DATABASE_URL=
STRIPE_API_KEY=
```

Un ordre important : ajoutez d'abord `.env` dans `.gitignore`, puis créez le fichier. Un fichier déjà suivi par Git reste suivi malgré le `.gitignore`.

### 3. Les secrets dans l'intégration continue

GitHub Actions stocke les secrets chiffrés au niveau du dépôt, de l'environnement ou de l'organisation (interface, ou `gh secret set NOM`). On les lit avec le contexte `secrets` :

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Déployer
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: ./deploy.sh
```

Quelques règles tirées de la documentation : GitHub masque les secrets dans les journaux, mais ce n'est pas une garantie absolue (n'affichez jamais un secret avec `echo`) ; les secrets ne sont pas transmis aux workflows lancés depuis un *fork* ; évitez de passer un secret en argument de ligne de commande, car il peut apparaître dans la liste des processus ; et pour un fournisseur cloud compatible, préférez l'authentification **OIDC** (un jeton temporaire émis pour chaque exécution) aux clés longue durée stockées en secret.

### 4. Détecter avant qu'il soit trop tard

Deux filets de sécurité complémentaires :

**En local, avec un hook pre-commit.** Un outil de détection analyse ce que vous allez commiter et refuse le commit s'il y trouve quelque chose qui ressemble à un secret. **Gitleaks** est un scanner open source très répandu. Avec le framework `pre-commit`, on ajoute dans `.pre-commit-config.yaml` :

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2   # exemple de la documentation : à mettre à jour
    hooks:
      - id: gitleaks
```

Puis `pre-commit install` active le hook, et `pre-commit autoupdate` met la version à jour. Pour auditer un dépôt existant, **historique compris** : `gitleaks git --report-path rapport.json`. À noter : l'auteur original de Gitleaks a lancé en 2026 un successeur, **Betterleaks**, annoncé comme remplaçant direct (mêmes options et mêmes fichiers de configuration). Le paysage des outils évolue, gardez le principe et vérifiez l'outil avant de l'adopter.

**Côté plateforme, avec la push protection de GitHub.** Le *secret scanning* détecte les secrets déjà présents dans un dépôt et lève des alertes. La **push protection** va plus loin : elle **bloque le push** qui contient un secret reconnu. Elle est activée par défaut pour votre compte lorsque vous poussez vers des dépôts publics. Pour les dépôts, elle doit être activée par un administrateur. Un contournement est possible en indiquant une raison (faux positif, test, « je corrige plus tard »), et il génère une alerte et une trace d'audit.

## Bonnes pratiques et pièges courants

- **Révoquez d'abord, nettoyez ensuite.** En cas de fuite, la première action est de **révoquer** le secret (le rendre inutilisable chez le fournisseur) puis de le remplacer par un nouveau. La documentation de GitHub est claire : une fois le secret révoqué, il n'est en général plus nécessaire de réécrire l'historique. Tant que la clé reste valable, quiconque a pu la lire peut s'en servir : la rapidité compte plus que l'élégance du nettoyage.
- **Réécrire l'historique est un dernier recours**, pour les données qui ne peuvent pas être révoquées (données personnelles, propriété intellectuelle). L'outil recommandé est `git-filter-repo`, mais les conséquences sont lourdes : hashes de commits modifiés, clones et forks qui conservent l'ancien contenu, pull requests affectées.
- **Vérifiez l'étendue de la fuite** : depuis quand le secret est exposé, où (historique, journaux CI, images Docker, captures d'écran), et s'il a été utilisé (journaux du fournisseur). Pour chercher une chaîne dans tout l'historique : `git log --all -S'NOM_DE_LA_VARIABLE' --oneline`.
- **Un secret par usage, avec le minimum de droits.** Une clé qui ne peut que lire un seul bucket fait bien moins de dégâts qu'une clé administrateur.
- **Ne mettez pas de secrets dans les images Docker** (instructions `ENV` ou `COPY .env`) : elles sont lisibles par quiconque récupère l'image.
- **Attention à Base64.** Encoder en Base64 n'est pas chiffrer : n'importe qui peut le décoder.
- **Ne réutilisez pas** le même secret entre développement et production.
- **Faux sentiment de sécurité** : un dépôt privé n'est pas un coffre-fort. Un collaborateur, un outil tiers ou un futur changement de visibilité peut l'exposer.

## En entretien

- **« Que faites-vous si vous commitez une clé d'API par erreur ? »** « Je la révoque immédiatement chez le fournisseur et j'en génère une nouvelle, car une clé poussée est considérée comme compromise. Ensuite je vérifie dans les journaux si elle a été utilisée, je corrige le code pour la lire depuis l'environnement, et je réécris l'historique seulement si la donnée ne peut pas être révoquée. »
- **« Comment évitez-vous que cela arrive ? »** « Configuration séparée du code avec des variables d'environnement, `.env` dans le `.gitignore` et un `.env.example` versionné, un hook pre-commit de détection comme Gitleaks, et la push protection activée sur le dépôt. »
- **« Où stockez-vous les secrets en production ? »** « Dans un gestionnaire de secrets, avec des droits minimaux par application, de la rotation et un journal d'accès. Dans le pipeline, j'utilise les secrets chiffrés de la plateforme, ou mieux, une authentification OIDC à jetons temporaires. »

## Mini-exercice (15 minutes)

1. Créez un petit projet Git vide. Ajoutez `.env` au `.gitignore`, puis créez un `.env` contenant `API_KEY=valeur-factice-123` et un `.env.example` avec `API_KEY=`.
2. Écrivez un script Python (ou une classe Java) qui lit `API_KEY` depuis l'environnement et échoue avec un message clair si elle est absente.
3. Installez `pre-commit` et ajoutez le hook Gitleaks de la leçon. Essayez de commiter un fichier contenant une fausse clé au format d'un fournisseur connu : observez si le commit est bloqué.
4. Lancez `gitleaks git` sur l'un de vos anciens projets (projet de cours, TP) et regardez ce qu'il remonte. Si un vrai secret apparaît, révoquez-le avant toute autre chose.
5. Bonus : sur GitHub, ouvrez les paramètres de sécurité d'un de vos dépôts et repérez où activer le secret scanning et la push protection.

## Sources

- [OWASP : Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [The Twelve-Factor App : III. Config](https://12factor.net/config)
- [GitHub Docs : à propos de la push protection](https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection)
- [GitHub Docs : supprimer des données sensibles d'un dépôt](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [GitHub Docs : utiliser des secrets dans GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [Spring Boot : Externalized Configuration (documentation 4.2)](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Gitleaks : dépôt officiel et documentation](https://github.com/gitleaks/gitleaks)
- [Help Net Security : Betterleaks, scanner de secrets open source (mars 2026)](https://www.helpnetsecurity.com/2026/03/19/betterleaks-open-source-secrets-scanner/)
