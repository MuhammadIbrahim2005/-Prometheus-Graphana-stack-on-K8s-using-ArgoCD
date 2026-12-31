# Kubernetes Alerts to Slack with Argo CD, Prometheus and Grafana

Prometheus and Grafana on Amazon EKS, installed by Argo CD, sending alerts to the Slack channel `#node-alerts`.

## Architecture

```mermaid
flowchart LR
    HELM["prometheus-community<br/>Helm repository"] --> ARGO["Argo CD"]
    subgraph EKS["Amazon EKS"]
        ARGO -->|installs and syncs| STACK
        subgraph STACK["namespace: observability"]
            KSM["kube-state-metrics"]
            PROM["Prometheus<br/>20Gi EBS volume"]
            GRAF["Grafana<br/>5Gi EBS volume"]
            PROM -->|scrapes| KSM
            GRAF -->|queries| PROM
        end
        CM["ConfigMap<br/>alert rules"] --> GRAF
        SEC["Secrets<br/>webhook and password"] --> GRAF
    end
    GRAF -->|incoming webhook| SLACK["Slack #node-alerts"]
```

## Files

| File | Purpose |
|---|---|
| `argocd/monitoring.yaml` | Argo CD Application for `kube-prometheus-stack` 96.14.0 |
| `alerting/grafana-alerts.yaml` | Slack contact point and three alert rules |

## Prerequisites

- An EKS cluster with Argo CD installed and `kubectl` access
- A StorageClass named `auto-ebs-gp3`
- A Slack incoming webhook: create an app at [api.slack.com/apps](https://api.slack.com/apps) (documentation: [api.slack.com](https://api.slack.com/)), switch on **Incoming Webhooks** and add one for `#node-alerts`

## Deploy

Run from the repository folder. Secrets are created in the cluster and never stored in Git.

```bash
kubectl create namespace observability
read -s -p "Slack webhook URL: " HOOK; echo
kubectl create secret generic slack-webhook -n observability --from-literal=url="$HOOK"
read -s -p "Grafana password: " PASS; echo
kubectl create secret generic grafana-admin -n observability --from-literal=admin-user=admin --from-literal=admin-password="$PASS"
unset HOOK PASS

kubectl apply -f argocd/monitoring.yaml
kubectl wait application/monitoring -n argocd --for=jsonpath='{.status.health.status}'=Healthy --timeout=10m
kubectl apply -f alerting/grafana-alerts.yaml
```

The alert rules are applied with `kubectl`, so run the last command again after changing them.

A successful deployment:

![Terminal output showing the secrets, Argo CD Application and alert rules being created](images/deploy.png)

## Alert rules

| Rule | Fires when | Wait | Severity | Tested |
|---|---|---|---|---|
| Kubernetes-Node-Down | A node is not Ready | 2m | critical | No |
| Kubernetes-Pod-Down | A pod is in the Failed phase | 1m | warning | Yes |
| Kubernetes-Pod-CrashLoop | A container is in CrashLoopBackOff | 1m | warning | No |

## Test

```bash
kubectl run alert-test --image=busybox --restart=Never -n observability -- sh -c "exit 1"
# wait for the Slack message, then:
kubectl delete pod alert-test -n observability
```

The alert as it arrives in Slack:

![Kubernetes-Pod-Down alert firing in the #node-alerts channel](images/slack-alert.png)

## Open Grafana

```bash
kubectl port-forward -n observability svc/prometheus-grafana 3000:80
```

Run this on your own computer (with cluster access), open `http://localhost:3000` and log in as `admin`.

## Troubleshooting

```bash
kubectl get application monitoring -n argocd
kubectl get pods,pvc -n observability
kubectl logs -n observability deploy/prometheus-grafana -c grafana --tail=200
```

## Clean up

This permanently deletes the monitoring data.

```bash
kubectl delete -f alerting/grafana-alerts.yaml
kubectl delete -f argocd/monitoring.yaml
kubectl delete namespace observability
```

Deleting the Application does not necessarily remove the installed resources. Check for leftover cluster-wide resources and CRDs.
