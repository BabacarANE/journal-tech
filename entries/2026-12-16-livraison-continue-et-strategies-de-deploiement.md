---
title: Livraison continue et stratégies de déploiement, mettre en production sans retenir son souffle
date: 2026-12-16
track: devops
topic: livraison-continue-et-strategies-de-deploiement
level: intermédiaire
reading: 10
summary: Une fois les tests au vert, comment la nouvelle version arrive-t-elle chez les utilisateurs ? Un pipeline GitHub Actions avec approbation, les stratégies rolling, blue-green et canary, et une bascule sans coupure à essayer sur votre machine.
---

## Pourquoi c'est important

L'intégration continue (vue la semaine dernière) répond à la question « ce code est-il sain ? ». Elle ne dit pas comment il arrive en production. Dans beaucoup d'équipes, la réponse reste une personne qui se connecte au serveur un vendredi soir, copie des fichiers, redémarre un service et espère. Si quelque chose casse, personne ne sait exactement quoi revenir en arrière.

Deux notions portent presque le même nom :

- La **livraison continue** (*continuous delivery*) : le logiciel est maintenu dans un état tel qu'il *peut* être mis en production à tout moment. La décision de le faire reste humaine.
- Le **déploiement continu** (*continuous deployment*) : chaque modification qui traverse le pipeline part *automatiquement* en production. Il suppose d'avoir d'abord réussi la livraison continue.

L'enjeu : livrer de petites modifications, souvent, avec un retour arrière préparé. Le programme de recherche **DORA** mesure cette capacité avec cinq indicateurs : le délai entre un commit et sa mise en production, la fréquence de déploiement, le temps de rétablissement après un déploiement raté, la part des déploiements qui exigent une intervention immédiate, et la part des déploiements non planifiés causés par un incident.

## Comment ça marche

### Le pipeline de déploiement

Un **artefact** est le paquet produit par le build (ici, une image Docker). Un **environnement** est un endroit où il tourne : la préproduction (*staging*), copie proche de la production, puis la production.

```
commit -> tests -> build de l'image (une seule fois)
                        |
                        v
                  staging -> test de fumée -> approbation -> production
```

La règle centrale : **construire une seule fois**, puis promouvoir le même artefact d'un environnement à l'autre. Si vous reconstruisez pour la production, vous livrez quelque chose que personne n'a testé. Un **test de fumée** (*smoke test*) est une vérification rapide après déploiement : l'application répond-elle, joint-elle ce dont elle a besoin ?

### Les stratégies de déploiement

| Stratégie | Principe | Retour arrière | Coût et contrainte |
|---|---|---|---|
| Recreate | On arrête l'ancienne version, puis on démarre la nouvelle | Redéployer l'ancienne | Simple, mais coupure de service |
| Rolling | On remplace les instances petit à petit | Nouveau remplacement progressif en sens inverse | Les deux versions coexistent |
| Blue-green | Deux environnements quasi identiques, on bascule le trafic de l'un à l'autre | Rebasculer | Il faut de la capacité en double |
| Canary | On envoie d'abord un petit groupe d'utilisateurs sur la nouvelle version, puis on élargit | Renvoyer tout le monde vers l'ancienne | Demande un routage fin et une bonne surveillance |

Pour un canary, le groupe peut être un échantillon aléatoire, les employés de l'entreprise ou une région.

### Déployer n'est pas activer

Un **feature flag** (drapeau de fonctionnalité) est un interrupteur dans le code ou la configuration. On peut ainsi déployer une fonctionnalité éteinte, puis l'activer plus tard sans redéployer. Contrepartie : chaque drapeau ajoute des chemins à tester. Prévoyez sa suppression dès sa création.

### Le cas de la base de données

Revenir à l'ancien code est facile, revenir sur une colonne supprimée ne l'est pas. Et avec rolling, blue-green ou canary, l'ancien et le nouveau code peuvent lire la même base. La méthode **expand and contract** procède en trois temps :

1. **Étendre** : ajouter la nouvelle colonne à côté de l'ancienne.
2. **Migrer** : déployer un code qui utilise la nouvelle, recopier les données, attendre que plus personne ne lise l'ancienne.
3. **Contracter** : supprimer l'ancienne, dans un déploiement ultérieur.

## Mise en place pas à pas

### 1. Un pipeline avec approbation sur GitHub Actions

Fichier `.github/workflows/cd.yml`, pour un projet Node.js avec un `Dockerfile`. Versions des actions : `checkout@v7`, `setup-node@v7`, `login-action@v4`, `build-push-action@v7`. L'image est publiée dans le registre de GitHub (`ghcr.io`), et son nom doit être en minuscules.

```yaml
name: CD

on:
  push:
    branches: [main]

permissions:
  contents: read

env:
  IMAGE: ghcr.io/votre-compte/mon-app

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - run: npm ci
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v7
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ env.IMAGE }}:${{ github.sha }}

  staging:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    concurrency:
      group: deploy-staging
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v7
      - run: ./scripts/deploy.sh staging "$IMAGE:$GITHUB_SHA"
      - run: curl --fail --retry 5 --retry-all-errors https://staging.example.com/health

  production:
    needs: staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v7
      - run: ./scripts/deploy.sh production "$IMAGE:$GITHUB_SHA"
      - run: curl --fail --retry 5 --retry-all-errors https://example.com/health
```

`scripts/deploy.sh` est **votre** script : son contenu dépend de l'hébergement (serveur en SSH, plateforme cloud, cluster). Les adresses `example.com` sont à remplacer.

Créez ensuite les environnements dans **Settings > Environments**. Sur `production`, cochez **Required reviewers** : le job attend qu'une personne désignée approuve (jusqu'à 6 personnes ou équipes, une seule approbation suffit, et sans réponse sous 30 jours le job échoue). Avec les offres Free, Pro et Team, cette protection n'existe que pour les dépôts publics.

Le bloc `concurrency` empêche deux déploiements simultanés du même environnement. Par défaut, un seul run peut patienter : un plus récent remplace celui qui attendait.

### 2. Un blue-green sur votre machine

Trois fichiers, avec les images `node:26-alpine` et `nginx:stable-alpine`. Nginx sert de **reverse proxy** : il reçoit les requêtes et les transmet à la version active.

`app/server.mjs` :

```js
import http from 'node:http';

const version = process.env.APP_VERSION ?? 'inconnue';

http
  .createServer((req, res) => {
    if (req.url === '/health') {
      res.writeHead(200).end('ok');
      return;
    }
    res.end(`version ${version}\n`);
  })
  .listen(3000);
```

`compose.yaml` :

```yaml
x-app: &app
  image: node:26-alpine
  command: node /app/server.mjs
  volumes:
    - ./app:/app:ro
  healthcheck:
    test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/health"]
    interval: 2s
    retries: 10

services:
  blue:
    <<: *app
    environment:
      APP_VERSION: "1.0"
  green:
    <<: *app
    environment:
      APP_VERSION: "2.0"
  proxy:
    image: nginx:stable-alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx:/etc/nginx/conf.d:ro
    depends_on:
      blue:
        condition: service_healthy
      green:
        condition: service_healthy
```

`nginx/default.conf` :

```nginx
upstream app {
    server blue:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://app;
    }
}
```

On démarre, on vérifie la version inactive, puis on bascule :

```bash
docker compose up -d --wait
curl http://localhost:8080        # version 1.0

# test de fumée sur green, qui ne reçoit pas encore de trafic
docker compose exec green wget -qO- http://127.0.0.1:3000/health

sed -i.bak 's/blue:3000/green:3000/' nginx/default.conf
docker compose exec proxy nginx -t
docker compose exec proxy nginx -s reload
curl http://localhost:8080        # version 2.0
```

Le rechargement se fait sans coupure : Nginx vérifie la nouvelle configuration, démarre de nouveaux processus de travail, et les anciens terminent leurs requêtes en cours avant de s'arrêter. Si la configuration est invalide, il garde l'ancienne. Pour revenir en arrière, on remet `blue` et on recharge.

### 3. Et avec Kubernetes ?

Kubernetes (leçon à venir) fait le rolling update nativement. Extrait d'un objet `Deployment`, à compléter avec le reste du manifeste :

```yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      containers:
        - name: app
          image: ghcr.io/votre-compte/mon-app:SHA_DU_COMMIT
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
```

`maxSurge` autorise un Pod (l'unité d'exécution) en plus des 4 demandés, `maxUnavailable: 0` interdit d'en avoir moins de disponibles. La **readiness probe** est la vérification qui dit si un conteneur est prêt à recevoir du trafic. On suit et on annule ainsi :

```bash
kubectl rollout status deployment/mon-app
kubectl rollout history deployment/mon-app
kubectl rollout undo deployment/mon-app
```

## Bonnes pratiques et pièges courants

- **Étiqueter les images avec le SHA du commit**, pas seulement `latest` : vous savez ce qui tourne et vers quoi revenir.
- **Déployer de la même façon partout.** Le script utilisé en staging est celui de la production ; seuls les paramètres changent.
- **Décider du retour arrière avant de déployer** : quelle commande, quel signal d'alerte, qui décide.
- **Environnement non configuré.** Si un workflow cite un environnement qui n'existe pas, GitHub le crée, sans aucune protection. Une faute de frappe dans `production` peut donc contourner l'approbation.
- **`cancel-in-progress: true` sur un déploiement** : à éviter, vous risquez d'interrompre une mise en production au milieu.
- **Croire Kubernetes capable de tout annuler seul.** Un rollout bloqué est signalé (`ProgressDeadlineExceeded`, après 600 secondes par défaut), mais il n'y a pas de retour arrière automatique.
- **Monter un seul fichier de configuration dans un conteneur.** `sed -i` remplace le fichier par un nouveau, et un montage de fichier unique continue de voir l'ancien. C'est pourquoi on monte ici le dossier `nginx/`.
- **Une sonde de santé trop optimiste.** Un `/health` qui répond toujours 200, comme dans notre exemple, prouve seulement que le processus tourne. En réel, faites-lui vérifier ce qui est indispensable.

## En entretien

- **« Différence entre livraison continue et déploiement continu ? »** « En livraison continue, chaque version validée est prête à partir, mais un humain décide du moment. En déploiement continu, elle part automatiquement. »
- **« Comment déployer sans coupure ? »** « En rolling update, on remplace les instances progressivement, avec une sonde de disponibilité. En blue-green, on prépare un second environnement et on bascule le trafic. En canary, on expose d'abord une petite part des utilisateurs et on surveille avant d'élargir. »
- **« Et la base de données ? »** « Je garde le schéma compatible avec les deux versions : j'ajoute d'abord, je migre, et je supprime seulement quand plus rien n'utilise l'ancien. »

## Mini-exercice (15 minutes)

1. Créez les trois fichiers du blue-green et lancez la pile.
2. Dans un second terminal, lancez `while true; do curl -s http://localhost:8080; sleep 0.2; done`.
3. Écrivez `bascule.sh`, qui prend `blue` ou `green` en argument, teste `/health` sur la cible, modifie la configuration, la valide, puis recharge Nginx. Commencez par `set -euo pipefail` pour arrêter le script à la première erreur, et utilisez `docker compose exec -T` dans le script.
4. Basculez dans les deux sens et observez la boucle : la version change sans erreur.
5. Revenez sur `blue`, arrêtez `green` avec `docker compose stop green`, puis tentez de basculer vers lui. Votre script doit refuser et le trafic rester sur `blue`.

## Sources

Le fichier Compose a été validé avec `docker compose config` (v5.8.1) et la bascule Nginx essayée hors conteneurs : les images n'ont pas été lancées lors de la rédaction.

- [Continuous Delivery, Martin Fowler](https://martinfowler.com/bliki/ContinuousDelivery.html)
- [Patterns de pipeline de déploiement (continuousdelivery.com)](https://continuousdelivery.com/implementing/patterns/)
- [Indicateurs DORA](https://dora.dev/guides/dora-metrics/)
- [Blue-green](https://martinfowler.com/bliki/BlueGreenDeployment.html), [canary](https://martinfowler.com/bliki/CanaryRelease.html), [expand and contract](https://martinfowler.com/bliki/ParallelChange.html) et [feature flags](https://martinfowler.com/articles/feature-toggles.html)
- [GitHub : gérer les environnements](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) et [règles de protection](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
- [GitHub : contrôler la concurrence](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
- [GitHub : publier une image Docker](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images)
- [Nginx, guide du débutant](https://nginx.org/en/docs/beginners_guide.html)
- [Docker Compose : ordre de démarrage](https://docs.docker.com/compose/how-tos/startup-order/) et [`docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/)
- [Montage d'un fichier unique et inode (discussion moby)](https://github.com/moby/moby/issues/15793)
- [Kubernetes : mise à jour sans coupure](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/), [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) et [sondes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
