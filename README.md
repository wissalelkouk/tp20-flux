# TP20 : GitOps avec Flux CD (et comparaison avec Argo CD)

**Auteure :** Wissal Elkouk
**Dépôt :** https://github.com/wissalelkouk/tp20-flux
**Outils :** K3s (v1.37.2), Flux CLI et contrôleurs (source v1.10.2, kustomize v1.10.2, helm v1.7.2, notification v1.10.1), Kustomize, Helm

Flux n'est pas une application avec une interface : c'est un ensemble de contrôleurs Kubernetes pilotés par des ressources personnalisées (`GitRepository`, `Kustomization`, `HelmRelease`) et par une CLI. Comme au TP19, Git est la source de vérité et l'agent installé dans le cluster tire les changements (modèle pull). Ce TP déploie l'application `traefik/whoami` avec Flux, puis compare les deux outils sur des faits observés.

Argo CD (TP19) tourne encore sur le même cluster. Les deux outils ne gèrent jamais les mêmes ressources : Argo CD utilise `whoami-dev`, `whoami-staging` et `whoami-prod`, Flux utilise `whoami-flux` et `whoami-helm`.

---

## 1. Structure du dépôt

```
tp20-flux/
├── apps/
│   ├── base/                    # Deployment, Service, ConfigMap communs
│   └── dev/                     # namespace whoami-flux, tag d'image
├── charts/
│   └── whoami/                  # chart Helm minimal (partie 4)
└── clusters/
    └── lab/
        ├── flux-system/         # écrit par flux bootstrap (gotk-components, gotk-sync)
        ├── apps.yaml            # Kustomization apps-dev
        └── helm-whoami.yaml     # HelmRelease whoami
```

---

## 2. Partie 1 : bootstrap

```bash
curl -s https://fluxcd.io/install.sh | sudo bash
flux check --pre
read -s -p "Token GitHub : " GITHUB_TOKEN; export GITHUB_TOKEN; echo
flux bootstrap github --owner=wissalelkouk --repository=tp20-flux \
  --branch=main --path=clusters/lab --personal
kubectl -n flux-system get pods
flux get sources git
flux get kustomizations
```

Le bootstrap crée le dépôt, y écrit les manifests de Flux, ajoute une clé de déploiement, puis s'installe dans le cluster à partir de ce dépôt : Flux se gère lui-même en GitOps.

### Incident rencontré : installation de la CLI et démarrage des contrôleurs

- Le script d'installation de la CLI est resté bloqué sur « Downloading metadata » (appel à `api.github.com`). Contournement : donner la version à installer (`FLUX_VERSION`) ou télécharger l'archive à la main.
- Le premier `flux bootstrap` a écrit les manifests dans le dépôt (commit `3398fb8`) mais a échoué avec `context deadline exceeded` et `deployment not ready` : les 4 pods attendaient le téléchargement de leurs images `ghcr.io/fluxcd/...`, lent sur cette VM. Les quatre images ont été tirées une par une avec `sudo k3s crictl pull`, puis les pods sont passés en `Running`.
- Le bootstrap, idempotent, a été relancé : il se termine par `all components are healthy`.

**Capture : bootstrap puis `flux get kustomizations`**

![Bootstrap Flux](captures/flux-bootstrap.png)

Source Git et Kustomization `flux-system` sont `READY True`, à la révision `main@sha1:3398fb85` :

![Sources et Kustomizations](captures/flux-sources.png)

### Ce que Flux a écrit dans le dépôt

`clusters/lab/flux-system/` contient `gotk-components.yaml` (les contrôleurs et les CRD) et `gotk-sync.yaml`, qui définit deux ressources :

| Ressource | Rôle | Valeurs clés |
|---|---|---|
| `GitRepository` `flux-system` | indique où lire le code | `ssh://git@github.com/wissalelkouk/tp20-flux`, branche `main`, intervalle 1 min, Secret `flux-system` |
| `Kustomization` `flux-system` | indique quoi appliquer | `path: ./clusters/lab`, `prune: true`, intervalle 10 min |

Tout ce qui est ajouté dans `clusters/lab/` est donc appliqué automatiquement.

### Rôle des contrôleurs

| Contrôleur | Rôle |
|---|---|
| source-controller | récupère les sources (dépôts Git, charts) et en stocke un artefact |
| kustomize-controller | construit (`kustomize build`) et applique les `Kustomization` |
| helm-controller | gère les `HelmRelease` (installation, mise à jour, rollback) |
| notification-controller | envoie les événements (fournisseurs et alertes) et reçoit des webhooks |

### Rôle de la clé de déploiement

Le bootstrap ajoute au dépôt une clé de déploiement (Settings > Deploy keys). La clé publique est chez GitHub, la clé privée dans le Secret `flux-system` du cluster. Elle permet à Flux, depuis le cluster, de lire le dépôt en SSH sans utiliser le token personnel, qui n'a servi que pour le bootstrap. Elle est limitée à ce seul dépôt et se révoque sans toucher au compte.

---

## 3. Partie 2 : application Kustomize

Le contenu de `flux-starter` est copié à la racine du dépôt sans toucher à `clusters/lab/flux-system/`. `clusters/lab/apps.yaml` est complété :

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps-dev
  namespace: flux-system
spec:
  interval: 1m
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./apps/dev
  prune: true     # supprimer du cluster les ressources retirées de Git
  wait: true      # attendre que le Deployment soit prêt
  timeout: 2m
```

Après le push (commit `81effb9`), `flux reconcile source git flux-system` fait passer `flux-system` à la nouvelle révision. Elle découvre `apps.yaml`, crée `apps-dev`, qui applique le namespace `whoami-flux`, le ConfigMap, le Service et le Deployment, puis attend qu'il soit prêt (`Health check passed`).

### Dérive : `kubectl scale` à 4 replicas

```bash
kubectl -n whoami-flux scale deploy whoami --replicas=4
```

Après l'intervalle de réconciliation (1 minute), le Deployment revient à 1 replica. Les journaux de Flux montrent `Deployment/whoami-flux/whoami configured` à la passe qui corrige la dérive, alors que les passes précédentes ne changeaient rien.

**Capture : replicas modifiés à la main puis rétablis par Flux**

![Dérive corrigée par Flux](captures/flux-drift.png)

**Comparaison avec le self-heal d'Argo CD :** au TP19, Argo CD a ramené les replicas à 2 en environ 8 secondes. Flux ne corrige qu'à son intervalle de réconciliation (ici 1 minute), ou immédiatement avec `flux reconcile kustomization apps-dev`.

### Erreur : un chemin cassé dans Git

Une faute volontaire est poussée : `../base` devient `../basee` dans `apps/dev/kustomization.yaml`. Le diagnostic se fait avec :

```bash
flux get kustomizations
flux logs --kind=Kustomization --name=apps-dev
kubectl -n flux-system describe kustomization apps-dev
```

`apps-dev` passe en `READY False` avec le message `kustomize build failed: ... '../basee' ... no such file or directory`. `Last Applied Revision` reste `81effb9c` : Flux n'applique pas une version qui ne se construit pas, et l'application déployée continue de tourner. `flux-system` reste `True`, car l'erreur est isolée à `apps-dev`. Un `git revert` corrige : la Kustomization redevient `True` à la révision `576b4f5d`.

**Capture : diagnostic d'une Kustomization en erreur**

![Kustomization en erreur](captures/flux-error.png)

Détail de l'événement `BuildFailed` dans `describe` :

![Événement BuildFailed](captures/flux-error-describe.png)

---

## 4. Partie 3 : suspendre et reprendre

```bash
flux suspend kustomization apps-dev
kubectl -n whoami-flux scale deploy whoami --replicas=3
sleep 70
kubectl -n whoami-flux get deploy whoami      # 3/3 conservé
flux resume kustomization apps-dev            # Git reprend la main
kubectl -n whoami-flux get deploy whoami      # retour à 1/1
```

Tant que la Kustomization est suspendue (`SUSPENDED True`), la modification manuelle est conservée, même après plus d'une minute. `flux resume` relance la réconciliation : Git reprend la main et les replicas reviennent à la valeur déclarée. C'est utile pour une opération de maintenance.

**Capture : `flux suspend` puis `flux resume`**

![Suspend et resume](captures/flux-suspend.png)

### Prune : suppression d'une ressource dans Git

`service.yaml` est retiré de `apps/base/` (le fichier et la ligne de `resources` dans `kustomization.yaml`), puis poussé (commit `6067316`). Comme `prune: true` est activé dans `apps.yaml`, Flux supprime le Service du cluster : une ressource retirée de Git disparaît aussi du cluster. Le `git revert` (commit `29c5cfe`) la fait recréer. C'est le même comportement que le prune d'Argo CD au TP19.

---

## 5. Partie 4 : HelmRelease

Le chart `whoami` du TP15 n'était pas disponible : un chart minimal équivalent a été écrit dans `charts/whoami/` (Deployment, Service, Ingress optionnel), avec les valeurs attendues par le TP (`replicaCount`, `image.tag`, `ingress.enabled`, `ingress.host`). `helm lint` ne signale aucune erreur.

`clusters/lab/helm-whoami.yaml` déclare le namespace `whoami-helm` et la release :

```yaml
spec:
  interval: 5m
  timeout: 1m
  chart:
    spec:
      chart: ./charts/whoami
      sourceRef: { kind: GitRepository, name: flux-system, namespace: flux-system }
  values:
    replicaCount: 2
    image: { tag: v1.10.1 }
    ingress: { enabled: true, host: whoami-flux.lab.local }
  install:
    remediation: { retries: 2 }
  upgrade:
    remediation: { retries: 2, strategy: rollback }
```

Résultat : Flux utilise Helm réellement. La release est visible avec `helm list -n whoami-helm` (révision 1, `deployed`, `Install complete`), avec 2 pods `Running` et l'Ingress `whoami-flux.lab.local`.

### Remédiation automatique

Le commit `a7eeed6` pousse `image.tag: v9.9.9`, un tag qui n'existe pas. La mise à jour échoue (`timeout waiting for ... Deployment ... InProgress`), puis le helm-controller fait un rollback, deux fois de suite (tentative initiale plus 2 retries) :

| Révision | Statut | Description |
|---|---|---|
| 3 | superseded | Rollback to 1 |
| 4 | failed | Upgrade "whoami" failed : timeout waiting for Deployment |
| 5 | superseded | Rollback to 3 |
| 6 | failed | Upgrade "whoami" failed : timeout waiting for Deployment |
| 7 | deployed | Rollback to 5 |

Pendant tout le test, les deux pods d'origine ont continué de tourner (aucune interruption). La HelmRelease reste `READY False` (`Helm rollback ... succeeded`) tant que Git demande un tag inutilisable : Flux signale l'écart entre Git et le cluster. Le `git revert` (commit `418ef9a`) la remet à `READY True` (`Helm upgrade succeeded ... whoami.v7`).

**Capture : `flux get helmreleases` et `helm history` avec remédiation**

![HelmRelease et remédiation](captures/helmrelease.png)

---

## 6. Partie 5 : comparaison Argo CD et Flux

| Critère | Argo CD | Flux |
|---|---|---|
| Installation et mise à jour | `kubectl apply` du manifeste officiel (7 pods ici). Il ne se gère pas lui-même par défaut. | `flux bootstrap` : Flux écrit ses manifests dans Git et se gère lui-même (4 pods ici). |
| Interface | UI web complète (arbre des ressources, diff, logs, historique), CLI `argocd`, CRD `Application`. | Pas d'UI native : CLI `flux` et CRD (`GitRepository`, `Kustomization`, `HelmRelease`). |
| Helm | Rend le chart (`helm template`) puis applique les manifests. | Utilise Helm réellement : release visible avec `helm list` et `helm history`, remédiation et rollback automatiques (observés ci-dessus). |
| Multi-environnement / multi-cluster | `ApplicationSet` (générateur `git` sur `envs/*`), `argocd cluster add`. | Une `Kustomization` par environnement. Multi-cluster par un dépôt partagé et des Kustomizations par cluster, ou `kubeConfig` distant. |
| RBAC et multi-tenant | RBAC propre à Argo CD et `AppProject` pour cloisonner. | S'appuie sur le RBAC Kubernetes (comptes de service par Kustomization, namespaces). |
| Notifications | Composant `argocd-notifications`. | `notification-controller` (`Provider` et `Alert`). |
| Automatisation des images | Projet séparé (Argo CD Image Updater). | Contrôleurs dédiés à installer (`ImageRepository`, `ImagePolicy`, `ImageUpdateAutomation`). |
| Courbe d'apprentissage | Plus rapide au départ grâce à l'interface. | Plus raide (CRD et CLI), mais très cohérent une fois compris. |

### Différences observées pendant les deux TP

| Situation | Argo CD (TP19) | Flux (TP20) |
|---|---|---|
| Dérive (`kubectl scale`) | corrigée en environ 8 s | corrigée à l'intervalle (1 min), ou tout de suite avec `flux reconcile` |
| Mauvaise version dans Git | `ImagePullBackOff`, application `Progressing`, retour par `git revert` | pour Helm, rollback automatique (`upgrade.remediation`) ; pour Kustomize, la version cassée n'est pas appliquée |
| Pause de la réconciliation | désactivation de l'auto-sync | `flux suspend` : les changements manuels sont conservés jusqu'à `flux resume` |
| Diagnostic | interface graphique et `argocd app get` | `flux get`, `flux logs`, `describe` sur la ressource |

### Quel outil recommander ?

**(a) Une équipe qui veut une interface visuelle partagée avec les développeurs : Argo CD.** L'interface montre l'état de chaque application, les diffs et les logs sans accès `kubectl`. Les développeurs voient eux-mêmes si leur changement est synchronisé, ce qui facilite la collaboration et le diagnostic.

**(b) Une plateforme qui gère cent clusters de façon autonome : Flux.** Il est piloté entièrement par des CRD et par Git, sans serveur central ni base d'état à faire passer à l'échelle. Chaque cluster réconcilie seul depuis Git (pull décentralisé), il se met à jour lui-même par le bootstrap, et le multi-tenant s'appuie sur le RBAC Kubernetes. Cela évite un point central à exploiter.

À nuancer : Argo CD sait aussi gérer plusieurs clusters (`ApplicationSet`, `cluster add`), et on peut ajouter une interface à Flux avec des outils tiers. Le choix dépend surtout du besoin de visibilité et de l'échelle.

---

## 7. Livrables

| Fichier | Contenu |
|---|---|
| `captures/flux-bootstrap.png` | `flux bootstrap` puis `flux get kustomizations` |
| `captures/flux-drift.png` | replicas modifiés à la main puis rétablis par Flux |
| `captures/flux-error.png` | diagnostic d'une Kustomization en erreur (`flux get`, `flux logs`) |
| `captures/flux-suspend.png` | `flux suspend` et `flux resume` |
| `captures/helmrelease.png` | `flux get helmreleases` et `helm history` avec remédiation |
| `captures/flux-sources.png`, `flux-error-describe.png` | captures complémentaires |

Historique des commits du dépôt `tp20-flux` :

```
734a7b1 docs: README du TP20 et captures
418ef9a Revert "test: tag cassé v9.9.9 pour la remédiation Helm"
a7eeed6 test: tag cassé v9.9.9 pour la remédiation Helm
033f093 feat(helm): chart whoami et HelmRelease avec remédiation
29c5cfe Revert "test(prune): suppression du Service"
6067316 test(prune): suppression du Service
576b4f5 Revert "test: faute volontaire dans apps/dev"
6fb8693 test: faute volontaire dans apps/dev
81effb9 feat(apps): Kustomization apps-dev et application whoami
3398fb8 Add Flux sync manifests
```

---

## 8. Bilan

- Flux se gère lui-même : après le bootstrap, ajouter un fichier dans `clusters/lab/` suffit pour déployer.
- Git reste la seule voie de changement : une dérive manuelle est corrigée à l'intervalle suivant, un build cassé n'est jamais appliqué.
- Pour Helm, Flux apporte une vraie remédiation : le rollback automatique a protégé l'application pendant un déploiement impossible.
- Limites : pas d'interface native, et une correction de dérive moins rapide qu'Argo CD (1 minute).
- Difficultés : script d'installation de la CLI bloqué sur l'API GitHub, images des contrôleurs très lentes à télécharger (tirage manuel avec `crictl pull`), chart du TP15 absent (chart minimal écrit pour la partie 4).
- Non réalisé : les défis facultatifs (automatisation des images, notification-controller).
