---
title: Infrastructure as code avec Terraform : décrire, planifier, appliquer
date: 2026-12-30
track: devops
topic: infrastructure-as-code-terraform
level: intermédiaire
reading: 9
summary: Plutôt que de cliquer dans une console cloud, on décrit l'infrastructure dans des fichiers versionnés. Le cycle init, plan, apply de Terraform, le rôle central du fichier d'état et un premier projet à reproduire sur votre machine avec Docker.
---

## Pourquoi c'est important

Dans les leçons précédentes, vous avez construit des images, orchestré des conteneurs et automatisé des déploiements. Mais sur quoi tout cela tourne-t-il ? Des serveurs, des réseaux, des bases de données, des règles d'accès. Si quelqu'un les crée à la main dans une console web, quatre problèmes apparaissent vite : personne ne sait exactement ce qui existe, l'environnement de test ne ressemble plus à celui de production, on ne peut pas relire ni annuler une modification, et reconstruire après un incident prend des jours.

L'**infrastructure as code** (IaC, « infrastructure comme code ») consiste à décrire cette infrastructure dans des fichiers texte, rangés dans Git comme du code applicatif. On obtient un historique, des revues de code, la possibilité de recréer un environnement à l'identique et de le détruire proprement.

**Terraform**, édité par HashiCorp, est l'outil le plus répandu pour cela. Il est **déclaratif** (vous décrivez le résultat voulu, pas les étapes pour y arriver) et **multi-fournisseurs** : le même outil pilote AWS, Azure, Google Cloud, mais aussi Docker, GitHub ou Cloudflare.

Au moment où j'écris, la dernière version stable est la 1.17.3 (2 décembre 2026). La version 1.17.0, du 21 octobre 2026, a notamment ajouté l'option `-minimal-refresh` et rendu Terraform Policy généralement disponible. Les concepts de cette leçon sont stables depuis longtemps.

## Comment ça marche

### Trois ingrédients

- Le **langage HCL** (*HashiCorp Configuration Language*) : une syntaxe lisible, dans des fichiers `.tf`, pour décrire des **ressources** (un conteneur, une machine virtuelle, un bucket de stockage).
- Les **fournisseurs** (*providers*) : des plugins qui savent parler à une API précise (Docker, AWS...). Terraform les télécharge depuis un registre public lors de l'initialisation.
- Le **fichier d'état** (*state*) : le carnet de Terraform. Il relie ce que vous avez écrit à ce qui existe réellement, et sert à calculer les différences. Par défaut, c'est un fichier local `terraform.tfstate`.

### Le cycle de travail

```
 écrire (.tf)  ->  terraform init   ->  terraform plan   ->  terraform apply
   dans Git        télécharge les        compare souhaité      exécute les
                   fournisseurs          / existant, ne         changements via
                                         modifie rien           les API
```

Le **plan** est le cœur du dispositif : Terraform lit votre configuration, consulte l'état, interroge les API et affiche ce qu'il compterait créer, modifier ou supprimer, sans rien toucher. Dans une équipe, on relit ce plan en revue de code avant de l'appliquer. Un plan peut aussi être enregistré dans un fichier, que `apply` exécutera tel quel, ce qui garantit que ce qui a été relu est bien ce qui sera appliqué.

Autre conséquence du modèle déclaratif : relancer `apply` sans changer les fichiers ne fait rien, puisque l'existant correspond déjà au souhaité. On parle d'opération **idempotente**.

### Terraform ou OpenTofu ?

En 2023, HashiCorp a fait passer Terraform de la licence open source MPL 2.0 à la Business Source License 1.1, plus restrictive. En réaction, la Linux Foundation a annoncé le 20 septembre 2023 **OpenTofu**, un fork communautaire resté open source, dont la première version stable (1.6.0) est sortie le 10 janvier 2024. Les deux outils partagent l'essentiel de la syntaxe et du fonctionnement. Savoir que les deux existent, et pourquoi, est un bon point de culture en entretien. La suite de la leçon utilise Terraform.

## Mise en place pas à pas

Version de référence : Terraform 1.17.3. Pour l'installer sous Ubuntu ou Debian, la documentation officielle propose d'ajouter le dépôt de paquets HashiCorp (clé de signature, fichier de sources, puis `sudo apt update && sudo apt install terraform`). Pour les autres systèmes (Homebrew, Windows, archives binaires), suivez la page officielle d'installation. Vérifiez ensuite :

```bash
terraform version
```

Il vous faut aussi Docker, que nous allons piloter : pas besoin de compte cloud pour apprendre.

### 1. Le fichier `main.tf`

Créez un dossier `tf-demo` et ce fichier :

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 4.0"
    }
  }
}

provider "docker" {}

variable "host_port" {
  description = "Port exposé sur votre machine"
  type        = number
  default     = 8080
}

resource "docker_image" "web" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "web" {
  name  = "tf-demo-web"
  image = docker_image.web.image_id

  ports {
    internal = 80
    external = var.host_port
  }
}

output "url" {
  value = "http://localhost:${var.host_port}"
}
```

Lecture du fichier :

- Le bloc `terraform` déclare le fournisseur nécessaire et une **contrainte de version** : `~> 4.0` signifie « toute version 4.x, pas la 5 ». Le fournisseur Docker utilisé ici est celui de la communauté (`kreuzwerker/docker`).
- `variable` rend la configuration paramétrable, avec une valeur par défaut.
- Dans `docker_container`, la ligne `image = docker_image.web.image_id` crée une **dépendance implicite** : Terraform en déduit tout seul qu'il doit d'abord obtenir l'image, puis lancer le conteneur. Il construit un graphe de dépendances et parallélise ce qui peut l'être.
- `output` affiche une valeur utile après l'application.

### 2. Initialiser, formater, valider

```bash
terraform init       # télécharge le fournisseur, crée .terraform/ et .terraform.lock.hcl
terraform fmt        # met en forme les fichiers .tf
terraform validate   # vérifie la syntaxe et la cohérence interne
```

### 3. Planifier puis appliquer

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

Le plan se termine par une ligne de bilan du type `Plan: 2 to add, 0 to change, 0 to destroy.` : deux ressources à créer (l'image et le conteneur). Les lignes précédées de `+` seront créées. Après l'application, ouvrez `http://localhost:8080` : la page d'accueil de Nginx s'affiche.

### 4. Provoquer une dérive et la corriger

Relancez `terraform plan` : « No changes ». Puis changez le port :

```bash
terraform plan -var="host_port=8081"
```

Terraform détecte que la configuration et l'existant diffèrent et vous montre la modification ou le remplacement à faire. Modifier le port d'un conteneur existant obligera sans doute à le recréer : c'est précisément le genre de détail que le plan vous révèle avant qu'il ne soit trop tard.

Même logique si quelqu'un supprime le conteneur à la main avec `docker rm -f tf-demo-web` : le prochain plan propose de le recréer, car Terraform rafraîchit l'état d'après la réalité avant de comparer.

### 5. Nettoyer

```bash
terraform destroy
```

Cette commande supprime toutes les ressources gérées dans le dossier courant, après confirmation. C'est l'un des grands avantages de l'IaC : un environnement de test se crée et se détruit en une commande, sans rien oublier.

## L'état en équipe : backend distant et verrouillage

Le fichier `terraform.tfstate` local pose problème dès qu'on est deux : chacun aurait sa propre version de la réalité. La solution est un **backend distant**, qui stocke l'état dans un espace partagé. Un backend fournit aussi un **verrouillage** (*locking*) : pendant qu'une personne applique des changements, les autres sont bloquées, ce qui évite deux écritures simultanées qui corrompraient l'état. Le verrouillage est optionnel et dépend du backend utilisé.

Un exemple courant avec le stockage S3 d'AWS :

```hcl
terraform {
  backend "s3" {
    bucket       = "mon-bucket-etat"
    key          = "projet/terraform.tfstate"
    region       = "eu-west-3"
    use_lockfile = true
  }
}
```

Avec `use_lockfile = true`, Terraform dépose un fichier de verrou à côté de l'état dans le bucket. L'ancienne méthode, qui reposait sur une table DynamoDB, est désormais marquée comme dépréciée dans la documentation. La documentation recommande aussi d'activer le versionnement du bucket pour pouvoir restaurer un état après une erreur. Les noms de bucket et la région ci-dessus sont des exemples à remplacer.

## Bonnes pratiques et pièges courants

- **Versionnez les `.tf` et le fichier `.terraform.lock.hcl`** : ce dernier enregistre la version exacte de chaque fournisseur et des empreintes de contrôle. Le committer permet à toute l'équipe d'utiliser les mêmes versions. Pour monter de version volontairement : `terraform init -upgrade`, puis relire la modification du fichier.
- **Ne versionnez jamais l'état ni le dossier `.terraform/`** : ajoutez-les à `.gitignore`. L'état peut contenir des secrets en clair (mots de passe de base de données, jetons). Marquer une variable comme `sensitive` masque seulement l'affichage dans le terminal, pas le stockage dans l'état.
- **Protégez l'état distant** : chiffrement au repos, accès limité aux personnes autorisées, journaux d'accès. Pour qu'une valeur ne soit pas écrite dans l'état du tout, la documentation indique les valeurs dites « éphémères » (*ephemeral*).
- **Ne modifiez pas à la main ce que Terraform gère** : sinon l'état et la réalité divergent. Si une ressource existe déjà hors Terraform, on l'**importe** dans l'état plutôt que de la recréer.
- **Lisez toujours le plan**, surtout les lignes de suppression ou de remplacement. En production, passez par un pipeline : `plan` dans la pull request, `apply` après validation (la logique de la leçon sur la livraison continue).
- **Découpez les projets** : un seul énorme fichier d'état pour toute l'entreprise ralentit tout le monde et augmente les risques. Séparez par environnement (développement, production) et par domaine, et réutilisez du code via des **modules** (des dossiers de configuration paramétrables).
- **Ne mettez pas de secrets dans les fichiers `.tf`** : passez-les par des variables d'environnement ou un gestionnaire de secrets.
- **`latest` pour l'image Nginx** sert ici à simplifier l'exercice. Dans un vrai projet, précisez une version, comme dans la leçon sur les bonnes pratiques Dockerfile.

## En entretien

- *« Qu'est-ce que l'infrastructure as code et pourquoi l'utiliser ? »* : « On décrit l'infrastructure dans des fichiers versionnés plutôt que de la configurer à la main. On gagne en reproductibilité, en traçabilité grâce à Git et aux revues, et on peut recréer ou détruire un environnement rapidement. »
- *« Comment fonctionne Terraform ? »* : « C'est un outil déclaratif. Je décris les ressources en HCL, `init` télécharge les fournisseurs, `plan` compare la configuration avec l'état et la réalité et affiche les changements, `apply` les exécute. Le fichier d'état fait le lien entre le code et les ressources réelles. »
- *« Pourquoi un backend distant avec verrouillage ? »* : « Pour que toute l'équipe partage le même état et que deux applications simultanées ne le corrompent pas. Comme l'état peut contenir des secrets, on le chiffre et on restreint les accès. »
- *« Terraform ou OpenTofu ? »* : « OpenTofu est un fork open source géré par la Linux Foundation, né après le passage de Terraform à la licence BSL en 2023. Les deux fonctionnent de façon très proche. »

## Mini-exercice (15 minutes)

1. Reproduisez le projet `tf-demo`, puis lancez `terraform init`, `plan` et `apply`. Ouvrez la page dans le navigateur.
2. Lancez `terraform plan` une seconde fois : que constatez-vous, et quel terme désigne cette propriété ?
3. Supprimez le conteneur avec `docker rm -f tf-demo-web`, puis lancez `terraform plan`. Que propose Terraform ?
4. Ouvrez `terraform.tfstate` (lecture seule) et repérez le conteneur et son image. Ajoutez ensuite `*.tfstate*` et `.terraform/` à un `.gitignore`.
5. Ajoutez une seconde ressource `docker_container` sur un autre port en réutilisant la même image, observez le plan, puis terminez par `terraform destroy`.

## Sources

- [Versions de Terraform publiées (HashiCorp)](https://releases.hashicorp.com/terraform/)
- [Journal des modifications de Terraform 1.17](https://github.com/hashicorp/terraform/blob/v1.17/CHANGELOG.md)
- [Installer Terraform sous Ubuntu et Debian](https://developer.hashicorp.com/terraform/cli/install/apt)
- [Présentation du workflow de base](https://developer.hashicorp.com/terraform/intro/core-workflow)
- [Commandes plan, apply et destroy](https://developer.hashicorp.com/terraform/cli/run)
- [L'état de Terraform](https://developer.hashicorp.com/terraform/language/state)
- [Stockage de l'état et verrouillage (backends)](https://developer.hashicorp.com/terraform/language/state/backends)
- [Backend S3](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Données sensibles dans l'état](https://developer.hashicorp.com/terraform/language/state/sensitive-data)
- [Fichier de verrouillage des dépendances](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [Fournisseur Docker (kreuzwerker)](https://github.com/kreuzwerker/terraform-provider-docker)
- [Annonce d'OpenTofu (Linux Foundation)](https://www.linuxfoundation.org/press/announcing-opentofu)
- [OpenTofu devient généralement disponible](https://opentofu.org/blog/opentofu-is-going-ga/)
