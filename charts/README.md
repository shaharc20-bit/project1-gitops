# charts/

`stress-app/` - a small load generator (stress-ng) with `values-dev.yaml`, `values-qa.yaml`, `values-prd.yaml`. Argo CD does not read this folder: it is the source used to render `systems/devops/<env>/stress-app.yaml` (command in the main README).

The Flask AWS Monitor chart is not here: it lives only in the code repo (`project1finel`, folder `chart/`).
