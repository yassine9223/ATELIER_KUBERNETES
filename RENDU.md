# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Yassine OUBELLA
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds :
   > - `k3d-lab-server-0` (rôle `control-plane`, k3s v1.35.5) : il héberge le plan de contrôle (API Server, scheduler, controller-manager, base d'état). Il décide où placer les pods et maintient l'état désiré.
   > - `k3d-lab-agent-0` et `k3d-lab-agent-1` (rôle `<none>`, ce sont les workers) : ils exécutent les pods applicatifs grâce au kubelet et au runtime de conteneurs (containerd).
   >
   > Sur un cluster « vide », `kubectl get pods -A` montre déjà des pods système dans le namespace `kube-system` : `coredns` (DNS interne), `traefik` (Ingress Controller), `svclb-traefik` (load balancer de k3s), `metrics-server`, `local-path-provisioner` (stockage), ainsi que les jobs `helm-install-traefik*`.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` liste les conteneurs `k3d-lab-server-0`, `k3d-lab-agent-0` et `k3d-lab-agent-1` (image `rancher/k3s:v1.35.5-k3s1`), ainsi que `k3d-lab-serverlb` (image `k3d-proxy`, le load balancer, qui publie `0.0.0.0:8081->80` et le port de l'API Server `6443`). Dans k3d, un nœud est donc simplement un **conteneur Docker qui exécute k3s**. Il joue le rôle d'une machine du cluster, et les pods tournent à l'intérieur de ce conteneur (conteneurs imbriqués).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un **Deployment** `web`, qui crée un **ReplicaSet** `web-<hash>`, qui crée à son tour un **Pod** `web-<hash>-<id>`. Le **Service** `web` (ClusterIP) a été créé séparément par `kubectl expose`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été créé aussitôt, **avec un nom différent** (`web-68d995574f-xr5gc` remplacé par `web-68d995574f-b72mg`, même ReplicaSet). Le ReplicaSet doit maintenir 1 réplica : quand le nombre réel de pods (0) ne correspond plus au nombre désiré (1), le contrôleur en recrée un. C'est la **boucle de réconciliation** (auto-réparation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Le système de fichiers d'un conteneur est **éphémère** : le nouveau pod est recréé à partir de l'image `nginx` d'origine, et toute modification faite à la main avec `exec` est perdue. Pour qu'un contenu persiste, il faut le décrire en dehors du conteneur (ConfigMap, volume, image).
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > `kubectl port-forward svc/web` ne passe pas réellement par le Service : au démarrage, il choisit **un seul pod** derrière le Service et ouvre un tunnel vers lui. Quand ce pod disparaît, le tunnel n'a plus de cible et se coupe (erreur visible dans `/tmp/web.log`). Il ne bascule pas automatiquement vers le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est **impératif** : il crée une ressource et échoue si elle existe déjà (`AlreadyExists`). `kubectl apply -f` est **déclaratif** : on décrit l'état désiré dans un fichier, et Kubernetes crée la ressource si elle n'existe pas ou calcule la différence pour la mettre à jour sinon. On peut le relancer autant de fois qu'on veut (idempotent), ce qui permet de versionner l'infrastructure dans Git.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` indique quels pods reçoivent le trafic, par leurs **labels** (ici `app: site`). Kubernetes tient à jour la liste de leurs IP dans les **Endpoints** du Service. Si aucun pod ne correspond, le Service existe toujours mais n'a **aucun endpoint** (`kubectl get endpoints site` est vide) : les requêtes échouent (connexion refusée ou timeout).

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-54dbc4f754-75hc4   1/1     Running   0          34s   10.42.1.6   k3d-lab-server-0   <none>           <none>
   site-54dbc4f754-gv6cz   1/1     Running   0          53s   10.42.0.7   k3d-lab-agent-0    <none>           <none>
   site-54dbc4f754-wnbjc   1/1     Running   0          43s   10.42.2.8   k3d-lab-agent-1    <none>           <none>
   ```
   > Un pod par nœud : le scheduler a réparti les 3 réplicas sur les 3 nœuds, y compris `k3d-lab-server-0`, car k3s n'interdit pas les pods applicatifs sur le control plane par défaut (pas de taint).
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod (`site-7886fd9f54-wztz7`) est resté en `0/1`, en `ErrImagePull` puis en `ImagePullBackOff`, pendant que les 3 anciens pods restaient `Running` (`kubectl get deploy site` : `3/3` prêts, `1` à jour). La cause exacte apparaît dans la section **Events** de `kubectl describe pod -l app=site` : `Failed to pull image "nginx:9.99" ... not found` (ce tag n'existe pas sur Docker Hub).
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le **rolling update** ne supprime les anciens pods que lorsque les nouveaux sont prêts. Comme le pod `nginx:9.99` n'est jamais devenu Ready, le rollout est resté bloqué et les anciens pods ont continué de servir le trafic : avec 3 réplicas, la stratégie par défaut (`maxUnavailable: 25%`, arrondi à 0) n'en retire aucun. Le Service n'envoie du trafic qu'aux pods prêts. `kubectl rollout undo` a ensuite rétabli la révision précédente (`nginx:1.28`), et `kubectl diff -f k8s/site/` était vide : cluster et fichiers de nouveau alignés.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://probable-funicular-jjqgx46q59j6hq9p-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui. `kubectl get deploy mario` l'affiche comme les autres. Le Deployment est identique à ceux créés en ligne de commande (Portainer ajoute au plus quelques labels ou annotations). Portainer et `kubectl` sont deux **clients** du même composant : l'**API Server** de Kubernetes. Portainer l'appelle depuis l'intérieur du cluster avec un ServiceAccount, `kubectl` depuis l'extérieur avec le kubeconfig.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > - **A (Ingress)** : `k8s/bonus/ingress.yaml` envoie `/` vers le Service `site:80` via Traefik, exposé sur le port 8081. Contrairement au `port-forward`, l'Ingress passe par le Service : il n'est attaché à aucun pod précis. En supprimant les 3 pods d'un coup, on observe environ 2 secondes d'erreurs (502 puis 504), le temps que les nouveaux pods soient prêts, puis le site répond à nouveau (200) sans rien relancer. Le `port-forward`, lui, reste cassé.
    > - **B (Probes et ressources)** : `readinessProbe` HTTP sur `/:80`, requests 50m/32Mi, limits 100m/64Mi. Testé dans le namespace `prod` : avec une probe sur `/nope`, nginx répond 404, donc le nouveau pod reste `0/1` (`Running` mais jamais Ready). Il ne reçoit aucun trafic, le rollout est bloqué et les 3 anciens pods continuent de servir. Un nouveau `kubectl apply` a remis la bonne probe.
    > - **C (Drain)** : `agent-0` passe en `Ready,SchedulingDisabled`. Ses pods (`site`, `portainer`, `local-path-provisioner`) sont évacués et recréés ailleurs : le pod `site` est parti sur `agent-1`, qui en héberge alors 2. Après `uncordon`, ils **ne reviennent pas** tout seuls : le scheduler ne place que les nouveaux pods et ne rééquilibre pas ceux qui tournent déjà.
    > - **D (Namespaces)** : `kubectl apply -n prod -f k8s/site/` crée une copie indépendante. Les mêmes noms (`site`, `site-html`) coexistent dans `default` et `prod`.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
