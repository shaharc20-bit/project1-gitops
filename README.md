# project1-gitops - what Argo CD deploys (Section 8)

GitOps repository. The code is in `project1finel`; Jenkins builds the image and writes here; Argo CD watches this repo and syncs the cluster.

```
systems/<department>/<env>/flask-aws-monitor.yaml   rendered manifest (helm template) - what Argo CD deploys
stress-app/{dev,qa,prd}/values.yaml                 per-environment values for charts/stress-app
charts/stress-app/                                  Helm chart of the stress (load) app
bonus-apps/{nginx,redis}/                           plain manifests (bonus apps)
applicationsets/                                    ApplicationSets: systems (flask), stress, bonus
```

Today: department `devops`, environments `dev`, `qa`, `prd`, app `flask-aws-monitor`.

## What was implemented
- **Rendered manifests per environment**: the code repo renders its Helm chart with `helm template -f values-<env>.yaml --set image.tag=<tag>` and the result is stored in `systems/<department>/<env>/<app>.yaml`. Jenkins writes `dev` on every build; `qa` and `prd` are promoted by a pull request. The chart itself is no longer copied here.
- **One ApplicationSet** (`applicationsets/systems-applicationset.yaml`, name `systems-manifests`) with the **Git files generator**: it reads the rendered files themselves (`systems/*/*/*.yaml`), and every file becomes one Argo CD Application (one file = one Application):
  - name `<department>-<env>-<file name>` (e.g. `devops-dev-flask-aws-monitor`), source = the folder of the file with `directory.include` set to that one file, so a new application is a new file and nothing else.
  - namespace `<department>-<env>` (e.g. `devops-dev`), created automatically. The environment is part of the namespace on purpose: dev, qa and prd would otherwise share one namespace and the same resource names.
  - `goTemplate: true` with `missingkey=error`; the name and the namespace come from `.path.segments` and `.path.filename`.
  - Other ApplicationSets: `stress-app-dev|qa|prd` (chart `charts/stress-app` + `stress-app/<env>/values.yaml`), `nginx`, `redis` (bonus apps).
  Terraform creates the Argo CD Application `applicationsets` that reads the folder `applicationsets/`.
- Automated sync with `prune` and `selfHeal`: a change in Git is applied without a click.

## Environment differences (flask-aws-monitor)
| | dev | qa | prd |
|---|---|---|---|
| replicas | 1 | 2 | 3 |
| service | NodePort 30501 | NodePort 30502 | ClusterIP + Ingress (`flask-prd.example.com`) |
| cpu / memory limit | 100m / 128Mi | 200m / 256Mi | 500m / 512Mi |
| image tag | set by Jenkins on every build | promoted by hand | promoted by hand |

`stress-app`: the load grows from dev to prd; prd also stresses memory and has an HPA (see the values files).

## Missing / blockers
- The `prd` manifest still uses an old image tag (`f6ba65b`); `dev` gets the new tag by itself after the first Jenkins build, `qa` and `prd` are promoted by a pull request.
- The manifests were rendered with `helm template` (Helm 4.3.2 here, the Jenkins job uses Helm 3); Jenkins overwrites the `dev` file on its first build, so differences in formatting are harmless.
- The old ApplicationSet `flask-aws-monitor` (Git directories + chart copy) was replaced by `systems-manifests`; after the change Argo CD prunes the old Applications `flask-aws-monitor-*` (namespaces `flask-dev|qa|prd`) and creates the new ones.
- Jenkins (a bot) commits `Deploy ...` directly to `main` here. That is the GitOps hand-over; people use feature branch -> dev -> pull request.

## Deploy / update
1. `terraform apply` (repo `project1-terraform`) installs k3s + Argo CD and creates the Application `applicationsets`.
2. Merge to `main` in `project1finel` -> Jenkins builds -> `systems/devops/dev/flask-aws-monitor.yaml` changes here -> Argo CD syncs. Check: `kubectl get applications -n argocd`.
3. Change an environment (replicas, limits, service): change `flask-app/values-<env>.yaml` in the code repo and render the manifest again (command below), or edit the manifest here in a feature branch; merge by pull request.
4. Promote a version to qa / prd (in the code repo folder, with the tag taken from `dev`):
   ```bash
   helm template flask-app flask-app -f flask-app/values-qa.yaml --set image.tag=<tag> > flask-aws-monitor.yaml
   ```
   Copy the file to `systems/devops/qa/flask-aws-monitor.yaml` (same for `prd`) in a feature branch and merge by pull request.
5. New environment or application: add the file `systems/<department>/<env>/<app>.yaml` - the ApplicationSet creates the Application by itself.
6. Rollback: `git revert` the commit.

Open dev: `http://<server-ip>:30501/`, qa: `http://<server-ip>:30502/`.
