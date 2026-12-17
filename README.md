# fareops-gitops

Declarative state of the FareOps cluster. Flux (in the `fareops` k3d cluster)
reconciles this repository; nothing here is applied with `kubectl apply` by hand.

- `clusters/local/` — Flux `GitRepository` + root `Kustomization`, plus the
  `infrastructure` and `apps` Kustomizations
- `infrastructure/` — namespaces, vendored Argo Rollouts, the monitoring stack
  (Prometheus, Alertmanager, Grafana) with memory caps for an 8 GB laptop, and
  `logging/`: a Filebeat DaemonSet that ships fareops pod logs and the labelled
  inference log to Logstash (ELK stack in `fareops/infra/elk`, Docker Compose)
- `apps/` — storage, MLflow, fare-api (Argo Rollouts canary, scaled 3–4 pods by a
  HorizontalPodAutoscaler on CPU), loop-controller, trainer Jobs

Writers: the CI deploy job — Jenkins (Docker Hub images) or GitHub Actions (GHCR
images), one of the two at a time — for image tags, the trainer (MODEL_VERSION on
model registration) and loop-controller (revert on failed canary). Everyone else
should open a pull request.
Contributor: Akshat Tyagi.
