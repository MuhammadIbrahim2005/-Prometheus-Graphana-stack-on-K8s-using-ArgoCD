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

## Prerequisites

- An Amazon EKS cluster, and a machine with `kubectl`, the AWS CLI and `openssl`
- A StorageClass for EBS volumes (check with `kubectl get storageclass`)
- A Slack workspace with a `#node-alerts` channel

## Step 1: Create the Slack webhook

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and create an app named **Grafana Alerts** (documentation: [api.slack.com](https://api.slack.com/)).
2. Switch on **Incoming Webhooks**.
3. Add a webhook for `#node-alerts` and copy the URL. It is a secret, so never commit it.

## Step 2: Connect to your cluster

```bash
aws eks update-kubeconfig --region <AWS_REGION> --name <CLUSTER_NAME>
kubectl get nodes
```

## Step 3: Install Argo CD

Skip this if `kubectl get pods -n argocd` already shows it running.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-repo-server --timeout=5m
```

## Step 4: Create the files

```bash
mkdir -p monitoring/argocd monitoring/alerting
cd monitoring
```

Monitoring stack. If your StorageClass is not `auto-ebs-gp3`, change it in both places.

```bash
cat > argocd/monitoring.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: monitoring
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: 96.14.0
    helm:
      releaseName: prometheus
      valuesObject:
        grafana:
          admin:
            existingSecret: grafana-admin
            userKey: admin-user
            passwordKey: admin-password
          envValueFrom:
            SLACK_WEBHOOK_URL:
              secretKeyRef:
                name: slack-webhook
                key: url
          sidecar:
            alerts:
              enabled: true
              label: grafana_alert
              labelValue: '1'
          persistence:
            enabled: true
            storageClassName: auto-ebs-gp3
            size: 5Gi
          deploymentStrategy:
            type: Recreate
        prometheus:
          prometheusSpec:
            storageSpec:
              volumeClaimTemplate:
                spec:
                  storageClassName: auto-ebs-gp3
                  accessModes:
                  - ReadWriteOnce
                  resources:
                    requests:
                      storage: 20Gi
  destination:
    server: https://kubernetes.default.svc
    namespace: observability
  syncPolicy:
    automated:
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
    - ServerSideApply=true
EOF
```

Slack contact point and alert rules:

```bash
cat > alerting/grafana-alerts.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-slack-alerts
  namespace: observability
  labels: {grafana_alert: "1"}
data:
  k8s-alerts.yaml: |
    apiVersion: 1
    contactPoints:
    - orgId: 1
      name: Slack-Node-Alerts
      receivers:
      - {uid: slack-node-alerts, type: slack, settings: {url: $SLACK_WEBHOOK_URL}}
    groups:
    - orgId: 1
      name: k8s-alerts
      folder: Kubernetes
      interval: 1m
      rules:
      - uid: k8s-node-down
        title: Kubernetes-Node-Down
        condition: C
        for: 2m
        noDataState: NoData
        execErrState: Error
        labels: {severity: critical}
        notification_settings: {receiver: Slack-Node-Alerts}
        data:
        - refId: A
          datasourceUid: prometheus
          relativeTimeRange: {from: 600, to: 0}
          model: {refId: A, instant: true, expr: 'kube_node_status_condition{condition="Ready",status="true"}'}
        - refId: C
          datasourceUid: __expr__
          relativeTimeRange: {from: 0, to: 0}
          model: {refId: C, type: threshold, expression: A, conditions: [{evaluator: {type: lt, params: [1]}}]}
      - uid: k8s-pod-down
        title: Kubernetes-Pod-Down
        condition: C
        for: 1m
        noDataState: NoData
        execErrState: Error
        labels: {severity: warning}
        notification_settings: {receiver: Slack-Node-Alerts}
        data:
        - refId: A
          datasourceUid: prometheus
          relativeTimeRange: {from: 600, to: 0}
          model: {refId: A, instant: true, expr: 'kube_pod_status_phase{phase="Failed"}'}
        - refId: C
          datasourceUid: __expr__
          relativeTimeRange: {from: 0, to: 0}
          model: {refId: C, type: threshold, expression: A, conditions: [{evaluator: {type: gt, params: [0]}}]}
      - uid: k8s-pod-crashloop
        title: Kubernetes-Pod-CrashLoop
        condition: C
        for: 1m
        noDataState: OK
        execErrState: Error
        labels: {severity: warning}
        notification_settings: {receiver: Slack-Node-Alerts}
        data:
        - refId: A
          datasourceUid: prometheus
          relativeTimeRange: {from: 600, to: 0}
          model: {refId: A, instant: true, expr: 'kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}'}
        - refId: C
          datasourceUid: __expr__
          relativeTimeRange: {from: 0, to: 0}
          model: {refId: C, type: threshold, expression: A, conditions: [{evaluator: {type: gt, params: [0]}}]}
EOF
```

## Step 5: Create the secrets

```bash
kubectl create namespace observability
read -s -p "Slack webhook URL: " HOOK; echo
kubectl create secret generic slack-webhook -n observability --from-literal=url="$HOOK"
PASS=$(openssl rand -hex 12)
kubectl create secret generic grafana-admin -n observability --from-literal=admin-user=admin --from-literal=admin-password="$PASS"
unset HOOK PASS
```

## Step 6: Deploy

```bash
kubectl apply -f argocd/monitoring.yaml
kubectl wait application/monitoring -n argocd --for=jsonpath='{.status.sync.status}'=Synced --timeout=10m
kubectl wait application/monitoring -n argocd --for=jsonpath='{.status.health.status}'=Healthy --timeout=10m
kubectl apply -f alerting/grafana-alerts.yaml
kubectl get pods,pvc -n observability
```

The alert rules are applied with `kubectl`, so run `kubectl apply -f alerting/grafana-alerts.yaml` again after changing them.

![Terminal output of a successful deployment](deploy.png)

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

![Kubernetes-Pod-Down alert firing in the #node-alerts channel](slack-alert.png)

## Open Grafana

```bash
kubectl port-forward -n observability svc/prometheus-grafana 3000:80
```

Run this on your own computer (with cluster access), open `http://localhost:3000` and log in as `admin`.

Get the password (do not share or screenshot it):

```bash
kubectl get secret grafana-admin -n observability -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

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
