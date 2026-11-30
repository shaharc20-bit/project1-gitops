# project1-gitops - what Argo CD deploys (Section 8)

GitOps repository. The code is in `project1finel`; Jenkins builds the image and writes here; Argo CD watches this repo and syncs the cluster.

```
systems/<department>/<env>/<app>.yaml    plain Kubernetes manifests (helm template output) - one file per application
ApplicationSet/systems-manifests.yaml    the one ApplicationSet that deploys every file under systems/
charts/stress-app/                       Helm chart (+ values-dev/qa/prd.yaml) used only to render systems/devops/<env>/stress-app.yaml
```

Today: department `devops`, environments `dev`, `qa`, `prd`.

| file | what it is |
|---|---|
| `systems/devops/<env>/flask-aws-monitor.yaml` | Flask AWS Monitor, rendered from the chart in the code repo |
| `systems/devops/<env>/stress-app.yaml` | load generator (stress-ng), rendered from `charts/stress-app` |
| `systems/devops/dev/nginx.yaml`, `redis.yaml` | bonus applications (plain manifests) |

## How it works
- **Rendered manifests**: the pipeline in the code repo runs `helm template flask-aws-monitor ./chart -f chart/values-<env>.yaml --set image.tag=<tag>` and commits the result to `systems/<department>/<env>/<app>.yaml`. Jenkins writes `dev` on every build; `qa` and `prd` are promoted by a pull request.
- **One ApplicationSet** (`ApplicationSet/systems-manifests.yaml`, name `systems-manifests`) with the **Git files generator** on `systems/*/*/*.yaml`: one file = one Argo CD Application, for every environment (dev, qa, prd).
  - name `<department>-<env>-<app>` (for example `devops-dev-flask-aws-monitor`, `devops-dev-stress-app`)
  - only that file is deployed (`directory.include`), into the namespace `<department>-<env>` (`devops-dev`, `devops-qa`, `devops-prd`), created automatically; the environment is in the namespace so dev, qa and prd do not collide
  - automated sync with `prune` and `selfHeal`, `goTemplate` with `missingkey=error`
- All three environments are deployed on the one lab cluster, each in its own namespace. The task example deploys only `dev` (`systems/*/dev/*.yaml`) and the department as namespace; here `qa` and `prd` are deployed too, as learned in the course.
- The application name comes from `.Release.Name` (first argument of `helm template`), so two applications in one namespace do not collide.
- Several applications share one namespace (for example `devops-dev`), so the quota of `stress-app` (`ResourceQuota` + `LimitRange`) is sized for all of them.

## Environment differences (flask-aws-monitor)
| | dev | qa | prd |
|---|---|---|---|
| replicas | 1 | 2 | 3 |
| service | NodePort 30501 | NodePort 30502 | ClusterIP + Ingress (`flask-prd.example.com`) |
| cpu / memory limit | 100m / 128Mi | 200m / 256Mi | 500m / 512Mi |
| image tag | set by Jenkins on every build | promoted by hand | promoted by hand |

`stress-app`: the load grows from dev to prd; prd also stresses memory and has an HPA (see `charts/stress-app/values-<env>.yaml`).

## Deploy / update
1. `terraform apply` (repo `project1finel-terraform`) installs k3s + Argo CD and creates the Application `applicationsets`, which applies `ApplicationSet/`.
2. Merge to `main` in `project1finel` -> Jenkins builds -> `systems/devops/dev/flask-aws-monitor.yaml` changes here -> Argo CD syncs. Check: `kubectl get applications -n argocd` and `kubectl -n devops-dev get pods`.
3. Change the load app: edit `charts/stress-app/values-<env>.yaml` and render it again (feature branch + pull request):
   ```bash
   helm template stress-app charts/stress-app -f charts/stress-app/values-dev.yaml | sed '/^# Source:/d' > systems/devops/dev/stress-app.yaml
   ```
4. Promote a version to qa / prd (in the code repo, with the tag taken from `dev`):
   ```bash
   helm template flask-aws-monitor ./chart -f chart/values-qa.yaml --set image.tag=<tag> | sed '/^# Source:/d' > flask-aws-monitor.yaml
   ```
   Copy the file to `systems/devops/qa/flask-aws-monitor.yaml` (same for `prd`) in a feature branch and merge by pull request.
5. New application or department: add `systems/<department>/<env>/<app>.yaml` - the ApplicationSet creates the Application by itself.
6. Rollback: `git revert` the commit.

Open dev: `http://<server-ip>:30501/`, qa: `http://<server-ip>:30502/`.

## Missing / blockers
- The `prd` manifest still uses an old image tag (`f6ba65b`); `dev` gets the new tag after the first Jenkins build.
- The manifests were rendered with Helm 4.3.2 here and the Jenkins job uses Helm 3; Jenkins overwrites the `dev` file on its first build, so differences in formatting are harmless.
- After the change Argo CD prunes the old Applications (`flask-aws-monitor-*`, `stress-app-*`, `nginx`, `redis`) and creates `devops-dev-*`, `devops-qa-*`, `devops-prd-*`; the old namespaces (`flask-*`, `stress-*`) stay empty and can be deleted with `kubectl delete ns`.
- The image tag is the short commit SHA (traceable) and not `BUILD_NUMBER` as in the example.
- Jenkins (a bot) commits `Deploy ...` directly to `main` here. That is the GitOps hand-over; people use feature branch -> dev -> pull request.
