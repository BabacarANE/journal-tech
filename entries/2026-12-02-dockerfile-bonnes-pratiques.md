---
title: Dockerfile, les bonnes pratiques pour des images petites, rapides et sûres
date: 2026-12-02
track: devops
topic: dockerfile-bonnes-pratiques
level: intermédiaire
reading: 9
summary: Un Dockerfile qui « marche » n'est pas forcément un bon Dockerfile. On voit comment l'ordre des instructions accélère les builds, comment les builds multi-étapes allègent l'image finale, et comment éviter les trois erreurs classiques : tourner en root, embarquer des secrets, figer une base qui bouge.
---

## Pourquoi c'est important

Dans les leçons précédentes, on a appris ce qu'est une image et comment lancer plusieurs conteneurs avec Compose. Reste une question : comment **construire** une bonne image ? Un **Dockerfile** est le fichier texte qui décrit, instruction par instruction, comment fabriquer une image. On peut en écrire un en cinq minutes, et il fonctionnera. Mais un Dockerfile écrit sans méthode produit souvent :

- des **builds lents** : la moindre modification d'une ligne de code réinstalle toutes les dépendances ;
- des **images volumineuses** : compilateurs, outils de test et fichiers inutiles voyagent jusqu'en production, ce qui allonge les déploiements et agrandit la surface d'attaque ;
- des **images risquées** : processus lancé en administrateur, mot de passe laissé dans une couche, base qui change sans prévenir.

En alternance, on vous demandera rarement de réciter les instructions Docker. En revanche, relire un Dockerfile et dire « ici, l'ordre invalide le cache, là, on tourne en root » est exactement le type de remarque qui montre de l'expérience.

## Comment ça marche

### Les couches et le cache

Chaque instruction qui modifie le système de fichiers (`RUN`, `COPY`, `ADD`) crée une **couche** (layer) de l'image. Au build, Docker parcourt le Dockerfile de haut en bas et réutilise le résultat mis en cache d'une étape tant que celle-ci n'a pas changé. Dès qu'une instruction est modifiée, **toutes les suivantes sont reconstruites**. La documentation officielle en tire la règle d'or : placer en haut les étapes coûteuses qui changent rarement, et en bas celles qui changent souvent.

Concrètement, votre code source change à chaque commit, alors que la liste de vos dépendances change rarement. On copie donc d'abord les fichiers de dépendances, on les installe, et seulement ensuite on copie le code :

```
COPY package.json package-lock.json   ->  rarement modifié, couche en cache
RUN npm ci                            ->  réutilisée tant que le lockfile ne bouge pas
COPY . .                              ->  modifié à chaque commit
RUN npm run build                     ->  seule cette partie est rejouée
```

### Le build multi-étapes

Pour compiler une application, il faut des outils (compilateur, `devDependencies`, etc.) qui ne servent plus une fois l'application construite. Le **build multi-étapes** (multi-stage build) consiste à écrire plusieurs instructions `FROM` dans un même Dockerfile. Chaque `FROM` ouvre une étape ; on peut la nommer avec `AS`, puis récupérer seulement certains fichiers d'une étape dans une autre avec `COPY --from=<étape>`. L'image finale ne contient que ce que sa dernière étape a copié : les outils de build restent dans les étapes précédentes. Autre avantage cité par la documentation : des étapes indépendantes peuvent être construites en parallèle.

On peut aussi s'arrêter à une étape précise avec `docker build --target <étape>`, par exemple pour déboguer l'étape de build.

### Le contexte de build

Quand vous lancez `docker build .`, le dossier `.` (le **contexte**) est transmis à Docker. Un fichier `.dockerignore`, de syntaxe proche de `.gitignore`, permet d'en exclure des fichiers : `node_modules` local, `.git`, journaux, fichiers de configuration locaux. Un contexte plus petit rend le build plus rapide, et évite qu'un fichier sensible soit copié par un `COPY . .` distrait.

## Mise en place pas à pas

On containerise une application Node.js dont le `package.json` définit un script `build` qui produit un dossier `dist/` (on suppose que le point d'entrée est `dist/server.js` et que l'application écoute sur le port 3000). Version utilisée : **Node.js 24**, branche LTS (support à long terme) « Krypton » : au moment de cette leçon, elle est en phase « Active LTS » d'après le calendrier officiel de Node.js, et le tag `24-slim` existe sur Docker Hub. La variante `slim` ne contient que le minimum nécessaire pour exécuter `node`, ce qui la rend plus légère que l'image par défaut.

D'abord le `.dockerignore`, à la racine du projet :

```
node_modules
.git
dist
*.log
.env
```

Puis le `Dockerfile` :

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim AS base
WORKDIR /app
COPY package.json package-lock.json ./

# Étape 1 : dépendances complètes + compilation
FROM base AS build
RUN --mount=type=cache,target=/root/.npm \
    npm ci
COPY . .
RUN npm run build

# Étape 2 : uniquement les dépendances de production
FROM base AS prod-deps
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# Étape 3 : l'image finale
FROM node:24-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

Construction et lancement :

```bash
docker build -t mon-api:1.0 .
docker run --rm -p 3000:3000 mon-api:1.0
```

### Ce que fait chaque choix

- **`# syntax=docker/dockerfile:1`** : cette première ligne demande à BuildKit (le moteur de build de Docker) d'utiliser la dernière version stable de la syntaxe Dockerfile, sans attendre une mise à jour de Docker. Elle est nécessaire pour utiliser proprement les options `--mount` ci-dessous.
- **`npm ci`** plutôt que `npm install` : `npm ci` installe exactement ce qui est décrit dans le fichier de verrouillage et échoue en cas d'écart. Le build est reproductible. `--omit=dev` écarte les dépendances de développement.
- **`RUN --mount=type=cache,target=/root/.npm`** : un répertoire de cache persistant entre les builds. Si une dépendance change, seul le paquet nouveau est téléchargé. Attention : ce cache n'est pas conservé dans l'image, et la documentation précise qu'il n'est pas inclus dans le cache exporté avec `--cache-to`, ce qui limite son intérêt sur certains serveurs d'intégration continue.
- **`COPY --from=...`** : on ne prend que `node_modules` de production et le dossier `dist`. Aucun code source, aucune dépendance de test dans l'image finale.
- **`--chown=node:node` et `USER node`** : sans l'option `--chown`, les fichiers copiés appartiennent à root (UID et GID 0). L'image Node officielle fournit un utilisateur à privilèges limités nommé `node`. Le guide OWASP sur Node.js et Docker recommande de l'utiliser avec `--chown`, car `USER` seul ne change pas le propriétaire des fichiers déjà copiés.
- **`CMD ["node", ...]` en forme exec** : la forme JSON (exec) lance le programme directement. La forme « shell » (`CMD node dist/server.js`) passe par `/bin/sh -c`, ce qui peut empêcher les signaux d'arrêt d'atteindre votre application.

## Bonnes pratiques et pièges courants

**1. Choisir une base de confiance et la figer raisonnablement.** Préférez les images officielles (badges « Docker Official Image » ou « Verified Publisher » sur Docker Hub) et des bases minimales (`slim`, `alpine`). Un tag comme `alpine:3.21` pointe vers la dernière révision de cette branche : le contenu peut donc changer d'un build à l'autre. Pour une reproductibilité totale, on peut figer un **digest** (`FROM alpine:3.21@sha256:...`), au prix de devoir mettre à jour soi-même les correctifs de sécurité (Dependabot sait le faire pour Docker). À éviter : `FROM node` sans tag, qui suit la version la plus récente.

**2. Attention à Alpine.** L'image `alpine` est petite, mais elle utilise la bibliothèque musl au lieu de glibc : certains logiciels, notamment avec des modules natifs, peuvent poser des problèmes de compatibilité. En cas de doute, `slim` est un compromis sûr.

**3. Ne jamais mettre de secret dans `ARG`, `ENV` ou `COPY`.** Ils persistent dans l'image et sont lisibles par quiconque la récupère. Pour un jeton nécessaire uniquement pendant le build (registre privé npm, par exemple), utilisez un **secret de build** :

```bash
docker build --secret id=npmrc,src=.npmrc -t mon-api:1.0 .
```

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/app/.npmrc \
    npm ci --omit=dev
```

Le secret n'est disponible que pendant cette instruction et n'est écrit dans aucune couche.

**4. Combiner `apt-get update` et `apt-get install` dans un même `RUN`.** Sinon, la ligne `update` peut être servie par le cache, et l'installation utilisera une liste de paquets périmée. Supprimez aussi `/var/lib/apt/lists` dans la même instruction pour alléger l'image.

**5. Un conteneur, une responsabilité.** La documentation recommande des conteneurs éphémères (qu'on peut arrêter, détruire et recréer avec un minimum de configuration) et centrés sur une seule tâche : la base de données et l'API vont dans deux services distincts.

**6. `COPY` plutôt que `ADD`** pour copier des fichiers locaux : `ADD` est réservé au téléchargement d'archives distantes (avec `--checksum` pour vérifier l'intégrité).

**7. Rebuilder pour récupérer les correctifs.** `docker build --pull` récupère une base plus récente même si une version est en cache ; `--no-cache` rejoue toutes les étapes mais ne récupère pas de nouvelle base. Les deux peuvent être combinés.

## En entretien

- **« Comment réduire la taille d'une image Docker ? »** « J'utilise un build multi-étapes : une étape pour compiler avec tous les outils, et une étape finale qui ne copie que les artefacts nécessaires, sur une base légère comme `slim`. J'ajoute un `.dockerignore` pour garder le contexte petit. »
- **« Pourquoi copier le `package.json` avant le reste du code ? »** « Pour tirer parti du cache de couches : tant que les dépendances ne changent pas, Docker réutilise l'étape d'installation, et seul le code modifié est reconstruit. »
- **« Quelles précautions de sécurité prenez-vous dans un Dockerfile ? »** « Utilisateur non-root, base officielle et minimale, versions figées, et aucun secret dans les couches : les jetons de build passent par des secrets BuildKit. »

## Mini-exercice (15 minutes)

1. Prenez un petit projet à vous (une API Node, Python ou Spring Boot) et écrivez un Dockerfile naïf : `FROM` sans tag, `COPY . .` puis installation des dépendances, sans `.dockerignore`.
2. Construisez-le : `docker build -t test:naif .`, notez la taille avec `docker image ls test`.
3. Modifiez un fichier source et rebuildez : constatez que les dépendances sont réinstallées.
4. Réécrivez le Dockerfile avec les trois changements de la leçon : ordre des `COPY`, build multi-étapes, `USER` non-root. Ajoutez le `.dockerignore`.
5. Rebuildez deux fois en modifiant un fichier source entre les deux : la seconde fois, les étapes de dépendances doivent s'afficher comme mises en cache. Comparez les tailles.
6. Bonus : lancez `docker run --rm test:optimise id` (adaptez au nom de votre image) pour vérifier que le processus ne tourne plus en root.

## Sources

- [Building best practices, Docker Docs](https://docs.docker.com/build/building/best-practices/)
- [Multi-stage builds, Docker Docs](https://docs.docker.com/build/building/multi-stage/)
- [Optimize cache usage in builds, Docker Docs](https://docs.docker.com/build/cache/optimize/)
- [Build secrets, Docker Docs](https://docs.docker.com/build/building/secrets/)
- [Dockerfile reference, Docker Docs](https://docs.docker.com/reference/dockerfile/)
- [Image officielle `node`, Docker Hub](https://hub.docker.com/_/node/)
- [Calendrier des versions de Node.js](https://github.com/nodejs/release)
- [Node.js Docker Cheat Sheet, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/NodeJS_Docker_Cheat_Sheet.html)
