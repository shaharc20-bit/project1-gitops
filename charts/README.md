# charts/

Helm chart used by an ApplicationSet.

- `stress-app/` - a small load generator (stress-ng) to test resource limits and the HPA per environment.

The Flask AWS Monitor chart is **not** here any more: it lives only in the code repo (`project1finel`, `helm/flask-app`). Jenkins renders it with `helm template` and the result is committed to `systems/<department>/<env>/` of this repo, so there is no second copy of the chart to keep in sync.
