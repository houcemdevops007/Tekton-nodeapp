# TP OKD — Déployer `nodeapp` avec un pipeline Tekton

TP CI/CD sur OKD 4.x avec Tekton : de l'application [`nodeapp`](https://github.com/houcemdevops007/nodeapp) (Express, port 3000) jusqu'à son déploiement en ligne.
**Aucun pod privilégié** : toutes les tâches tournent en SCC `restricted-v2`, l'image est construite par le builder d'OKD (BuildConfig binaire).

👉 Ouvrir **[index.html](index.html)** dans un navigateur (ou via GitHub Pages).

## Le pipeline `nodeapp-ci-cd`

```
cloner ➜ tester ➜ construire ➜ deployer ➜ verifier
```

| Tâche | Rôle |
|---|---|
| `nodeapp-git-clone` | clone du dépôt dans le workspace, résultat `commit` |
| `nodeapp-tests` | `npm install`, syntaxe, démarrage + test HTTP |
| `nodeapp-build` | BuildConfig binaire (stratégie Docker) créée au 1er run, `oc start-build --from-dir`, résultats `IMAGE_DIGEST` / `IMAGE`, tag = SHA du commit |
| `nodeapp-deploy` | Deployment / Service / Route, image par digest, attente du rollout |
| `nodeapp-verify` | appel du Service et contrôle de la réponse |

## Lancement rapide

```bash
oc project tp-etudiantXX

# ServiceAccount du pipeline avec le rôle edit dans le projet
oc create sa pipeline                       # "already exists" = OK
oc policy add-role-to-user edit -z pipeline

oc apply -f manifests/task-git-clone.yaml -f manifests/task-tests.yaml \
         -f manifests/task-build.yaml -f manifests/task-deploy.yaml \
         -f manifests/task-verify.yaml -f manifests/pipeline-nodeapp.yaml
oc create -f manifests/pipelinerun-nodeapp.yaml     # create (generateName), pas apply
tkn pipelinerun logs --last -f
```

Aucun nom de projet n'est écrit dans les manifestes : ils fonctionnent tels quels dans n'importe quel projet.

## Prérequis
- Tekton installé (Tekton Operator communautaire ou OpenShift Pipelines)
- StorageClass par défaut (workspace en `volumeClaimTemplate`)
- ImageStream `cli` dans le namespace `openshift`
- Accès Internet depuis le cluster (GitHub, npm, Docker Hub pour `node:18`)

---
Khlifi Houcem / Lead DevSecOps & Cloud
