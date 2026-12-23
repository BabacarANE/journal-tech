---
title: Kubernetes, les concepts de base : Pods, Deployments et Services
date: 2026-12-23
track: devops
topic: kubernetes-concepts-de-base
level: débutant
reading: 9
summary: Docker lance un conteneur, Kubernetes en fait tourner des dizaines et les garde en vie. Le rôle de chaque composant du cluster, les trois objets à connaître (Pod, Deployment, Service) et un déploiement avec retour arrière à reproduire sur votre machine.
---

## Pourquoi c'est important

Dans les leçons précédentes, vous avez construit des images et lancé des conteneurs avec Docker et Docker Compose. Cela suffit pour développer sur son poste. En production, de nouvelles questions apparaissent : que se passe-t-il si un conteneur plante à 3 h du matin ? Comment faire tourner trois copies de l'application pour absorber la charge ? Comment mettre à jour sans couper le service ? Sur quelle machine placer chaque conteneur ?

**Kubernetes** (souvent abrégé « K8s ») est un système open source d'**orchestration de conteneurs** : vous décrivez l'état souhaité (« je veux trois copies de cette image, joignables sur ce nom »), et il travaille en continu pour que la réalité corresponde à cette description. C'est la plateforme que l'on retrouve dans beaucoup d'offres DevOps, et même un profil fullstack ou data gagne à en connaître le vocabulaire.

Au moment où j'écris, la version la plus récente est la 1.38, publiée le 16 décembre 2026 (les trois dernières versions mineures, 1.38, 1.37 et 1.36, reçoivent des correctifs). Les concepts de cette leçon sont stables d'une version à l'autre.

## Comment ça marche

### Un cluster, deux étages

Un **cluster** est un ensemble de machines (les **nœuds**) pilotées ensemble. Il comporte :

- Le **plan de contrôle** (*control plane*), le « cerveau » :
  - `kube-apiserver` : la porte d'entrée, il expose l'API HTTP. Tout passe par lui, y compris vos commandes.
  - `etcd` : la base clé-valeur cohérente et hautement disponible où l'API server range tout l'état du cluster.
  - `kube-scheduler` : il repère les Pods qui n'ont pas encore de nœud et en choisit un adapté.
  - `kube-controller-manager` : il fait tourner les **contrôleurs**, des boucles qui comparent l'état réel à l'état voulu et corrigent l'écart.
  - `cloud-controller-manager` (facultatif) : le lien avec un fournisseur cloud.
- Les composants de **chaque nœud** :
  - `kubelet` : l'agent qui s'assure que les Pods et leurs conteneurs tournent bien.
  - `kube-proxy` (facultatif) : il maintient les règles réseau qui font fonctionner les Services.
  - le **moteur de conteneurs** (*container runtime*) : le logiciel qui lance réellement les conteneurs.

### Le principe central : l'état désiré

```
Vous (kubectl apply)  ->  API server  ->  etcd (état désiré)
                                             ^
        contrôleurs : "réel != désiré ?" ----+
                |
                v
   scheduler place les Pods -> kubelet les lance sur le nœud
```

Vous ne dites pas « démarre un conteneur », vous déclarez un état dans un fichier **YAML** (le format de configuration lisible utilisé partout dans l'écosystème). Si un Pod disparaît, un contrôleur constate l'écart et en recrée un. Ce modèle **déclaratif** est la grande différence avec un script de déploiement.

### Les objets à connaître

| Objet | Rôle |
|---|---|
| **Pod** | La plus petite unité déployable : un ou plusieurs conteneurs qui partagent le même réseau. Éphémère, son adresse IP change à chaque recréation. |
| **ReplicaSet** | Maintient un nombre donné de Pods identiques. On le manipule rarement directement. |
| **Deployment** | Gère un ensemble de Pods et leurs ReplicaSets : nombre de copies, mises à jour progressives, retour arrière. |
| **Service** | Un point d'accès stable (nom et adresse) devant un groupe de Pods choisis par leurs **étiquettes** (*labels*, des paires clé-valeur). |
| **ConfigMap / Secret** | La configuration, et les données sensibles, injectées dans les Pods. |
| **Namespace** | Un « dossier » logique qui sépare des ressources au sein d'un même cluster. |

Un Pod étant éphémère, on ne s'adresse jamais à lui directement : on crée un Deployment qui le gère, et un Service qui donne une adresse stable.

### Les types de Service

- **ClusterIP** (par défaut) : adresse interne, joignable uniquement depuis le cluster.
- **NodePort** : ouvre un port statique sur chaque nœud (plage par défaut : de 30000 à 32767). Un ClusterIP est créé aussi.
- **LoadBalancer** : demande un répartiteur de charge externe, en général fourni par le cloud.
- **ExternalName** : un simple alias DNS vers un nom externe, sans proxy.

À l'intérieur du cluster, un Service nommé `hello` dans le namespace `default` est joignable par son nom court `hello` depuis le même namespace, ou par `hello.default.svc.cluster.local`.

## Mise en place pas à pas

Version de référence : Kubernetes 1.38. Il vous faut un cluster local (par exemple **minikube**, suivez sa procédure d'installation officielle, un moteur de conteneurs comme Docker et l'outil en ligne de commande `kubectl`). Démarrez-le avec :

```bash
minikube start
kubectl get nodes
```

### 1. Le fichier `app.yaml`

Un Deployment de trois copies et un Service devant elles. L'image `agnhost` est celle que la documentation officielle utilise pour ses exemples.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
  labels:
    app: hello
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: hello
        image: registry.k8s.io/e2e-test-images/agnhost:2.66.1
        args: ["netexec", "--http-port=8080"]
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /readyz
            port: 8080
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: hello
spec:
  selector:
    app: hello
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

Points de lecture : le `selector` du Deployment doit correspondre aux étiquettes du modèle de Pod (`template.metadata.labels`), sinon l'API le refuse, et il ne peut plus être changé après la création. Le Service choisit ses Pods avec la même étiquette `app: hello`. Il écoute sur le port 80 (`port`) et redirige vers le port 8080 du Pod (`targetPort`). La **sonde de disponibilité** (*readiness probe*) indique à Kubernetes quand un conteneur est prêt à recevoir du trafic.

### 2. Appliquer et observer

```bash
kubectl apply -f app.yaml
kubectl get deployments,pods,services
kubectl rollout status deployment/hello
```

Pour tester le Service depuis votre machine sans l'exposer :

```bash
kubectl port-forward service/hello 8080:80
# dans un autre terminal : curl http://localhost:8080/readyz
```

### 3. Mettre à jour, puis revenir en arrière

On change la version de l'image (ici une version plus ancienne de la même image, peu importe pour la démonstration) :

```bash
kubectl set image deployment/hello hello=registry.k8s.io/e2e-test-images/agnhost:2.53
kubectl rollout status deployment/hello
kubectl rollout history deployment/hello
kubectl rollout undo deployment/hello
```

Par défaut, la mise à jour est **progressive** (*rolling update*) : le Deployment crée de nouveaux Pods et supprime les anciens par vagues, avec au plus 25 % de Pods indisponibles et 25 % de Pods supplémentaires pendant la transition. Le service continue donc de répondre. `rollout undo` revient à la révision précédente. Le Deployment conserve par défaut 10 anciens ReplicaSets, c'est ce qui rend ces retours possibles.

### 4. Changer le nombre de copies

```bash
kubectl scale deployment/hello --replicas=5
```

Attention : relancer ensuite `kubectl apply -f app.yaml` écraserait ce réglage manuel avec la valeur du fichier. Le fichier doit rester la source de vérité.

### 5. Nettoyer

```bash
kubectl delete -f app.yaml
minikube stop
```

## Bonnes pratiques et pièges courants

- **Ne créez pas de Pods « nus »** : sans Deployment, un Pod supprimé ou un nœud en panne n'est pas remplacé.
- **Mettez les fichiers YAML dans Git** et appliquez-les depuis un pipeline : le dépôt devient la source de vérité (c'est la logique de la leçon sur la livraison continue).
- **Ajoutez des sondes** : la sonde de disponibilité (*readiness*) retire un Pod non prêt des destinataires du Service sans le tuer ; la sonde de vivacité (*liveness*) redémarre un conteneur bloqué ; la sonde de démarrage (*startup*) laisse le temps aux applications lentes à démarrer.
- **Ne mettez jamais `latest` comme étiquette d'image** en production : on ne sait plus quelle version tourne, ni laquelle restaurer. Précisez une version, voire un condensat (*digest*).
- **Un Secret n'est pas chiffré par défaut** : ses valeurs sont seulement encodées en base64 (ce n'est pas du chiffrement) et stockées en clair dans `etcd`. Il faut activer le chiffrement au repos et limiter finement les droits d'accès (RBAC, le contrôle d'accès par rôles). Savoir lister les Secrets ou créer un Pod qui en utilise un revient à pouvoir les lire.
- **Une étiquette erronée casse le lien** : si le `selector` du Service ne correspond à aucun Pod, il n'a aucun destinataire. Vérifiez avec `kubectl get pods --show-labels` en cas de doute.
- **Débogage de base** : `kubectl describe pod <nom>` pour les événements, `kubectl logs <nom>` pour la sortie de l'application.
- **Kubernetes n'est pas toujours la bonne réponse** : pour une petite application, Docker Compose sur un serveur, ou un service géré (PaaS), est souvent plus simple à exploiter.

## En entretien

- *« Qu'apporte Kubernetes par rapport à Docker ? »* : « Docker construit et lance des conteneurs. Kubernetes les orchestre sur plusieurs machines : il les place, les relance s'ils tombent, gère le nombre de copies, les mises à jour progressives et l'accès réseau. On décrit un état désiré en YAML et des contrôleurs le maintiennent. »
- *« Différence entre Pod, Deployment et Service ? »* : « Le Pod est l'unité qui exécute les conteneurs, éphémère. Le Deployment garantit un nombre de Pods et gère les mises à jour et retours arrière. Le Service donne une adresse stable devant des Pods choisis par étiquettes. »
- *« Comment mettre à jour sans coupure ? »* : « Avec une mise à jour progressive du Deployment et une sonde de disponibilité : les nouveaux Pods reçoivent du trafic seulement quand ils sont prêts, et `rollout undo` permet de revenir en arrière. »

## Mini-exercice (15 minutes)

1. Démarrez un cluster local et appliquez `app.yaml`.
2. Supprimez un Pod avec `kubectl delete pod <nom>` puis observez avec `kubectl get pods` : que se passe-t-il, et pourquoi ?
3. Modifiez `app: hello` en `app: hallo` dans le `selector` du **Service** seulement, appliquez, puis lancez `kubectl port-forward service/hello 8080:80`. Qu'observez-vous ? Corrigez ensuite l'erreur.
4. Provoquez un déploiement raté (par exemple une étiquette d'image qui n'existe pas), observez `kubectl rollout status` et les Pods en erreur, puis revenez à la version précédente avec `rollout undo`.

## Sources

- [Kubernetes, versions et fin de support](https://kubernetes.io/releases)
- [Composants de Kubernetes](https://kubernetes.io/docs/concepts/overview/components/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Sondes de vivacité, de disponibilité et de démarrage](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Bonnes pratiques pour les Secrets](https://www.kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward)
- [Tutoriel Hello Minikube](https://kubernetes.io/docs/tutorials/hello-minikube/)
