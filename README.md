# TP OKD — Déployer `nodeapp` avec un pipeline Tekton

TP CI/CD sur OKD 4.x avec OpenShift Pipelines : de l'application [`nodeapp`](https://github.com/houcemdevops007/nodeapp) (Express, port 3000) jusqu'à son déploiement en ligne.

👉 Ouvrir **[index.html](index.html)** dans un navigateur (ou via GitHub Pages).

## Le pipeline `nodeapp-ci-cd`

```
cloner ➜ tester ➜ construire ➜ deployer ➜ verifier
```

| Tâche | Origine | Rôle |
|---|---|---|
| `cloner` | `git-clone` (OpenShift Pipelines, cluster resolver) | clone du dépôt, résultat `COMMIT` |
| `tester` | `nodeapp-tests` | `npm install`, syntaxe, démarrage + test HTTP |
| `construire` | `buildah` (OpenShift Pipelines, cluster resolver) | build du Dockerfile, push dans le registre interne, tag = SHA du commit |
| `deployer` | `nodeapp-deploy` | Deployment / Service / Route, image par digest, attente du rollout |
| `verifier` | `nodeapp-verify` | appel du Service et contrôle de la réponse |

## Lancement rapide

Remplacer `XX` par son numéro de candidat dans `manifests/pipeline-nodeapp.yaml`.

```bash
oc project tp-etudiantXX
oc apply -f manifests/task-tests.yaml -f manifests/task-deploy.yaml \
         -f manifests/task-verify.yaml -f manifests/pipeline-nodeapp.yaml
oc create -f manifests/pipelinerun-nodeapp.yaml     # create (generateName), pas apply
tkn pipelinerun logs --last -f
```

## Prérequis
- OpenShift Pipelines installé, tâches `git-clone` et `buildah` dans le namespace `openshift-pipelines`
- StorageClass par défaut (workspace en `volumeClaimTemplate`)
- Accès Internet depuis le cluster (GitHub, npm, Docker Hub pour `node:18`)

---
Khlifi Houcem / Lead DevSecOps & Cloud
