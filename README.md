# Kubernetes Alerts to Slack with Grafana

Send a Slack message to `#node-alerts` when something goes wrong in an Amazon EKS cluster, so nobody has to watch Grafana all the time.

## Architecture

```mermaid
flowchart LR
    subgraph EKS["Amazon EKS cluster (namespace: observability)"]
        K8S["Kubernetes objects<br/>nodes and pods"]
        KSM["kube-state-metrics<br/>exposes kube_* metrics"]
        PROM["Prometheus<br/>scrapes and stores metrics"]
        GRAF["Grafana Alerting<br/>evaluates rules every 1 min"]
        K8S --> KSM
        PROM -->|scrape| KSM
        GRAF -->|PromQL query| PROM
    end
    GRAF -->|"contact point: Slack-Node-Alerts<br/>(incoming webhook over HTTPS)"| SLACK["Slack<br/>#node-alerts"]
    SHELL["AWS CloudShell<br/>alerts.py"] -.->|"kubectl port-forward<br/>Grafana HTTP API"| GRAF
```

### How an alert travels

1. `kube-state-metrics` reports the state of nodes and pods.
2. Prometheus collects those metrics.
3. Grafana checks each rule every minute. A rule that stays true for its wait period starts firing.
4. Grafana sends the alert to the Slack incoming webhook.
5. The message appears in `#node-alerts`.

## Environment

| Item | Value |
|---|---|
| Cluster | `<EKS_CLUSTER_NAME>` in `<AWS_REGION>` |
| Namespace | `observability` |
| Grafana | v13.0.2, service `prometheus-grafana` |
| Slack workspace | `<SLACK_WORKSPACE>` |
| Slack channel | `#node-alerts` |
| Slack app | Grafana Alerts |
| Contact point | `Slack-Node-Alerts` |

## Prerequisites

- An EKS cluster with Prometheus, kube-state-metrics and Grafana already running
- `kubectl` access to the cluster (for example from AWS CloudShell)
- The Grafana admin password
- A Slack workspace where you can add apps

## 1. Set up Slack

1. Create the workspace and the `#node-alerts` channel.
2. Go to [api.slack.com/apps](https://api.slack.com/apps) and create a blank app named **Grafana Alerts**. General API documentation is at [api.slack.com](https://api.slack.com/).
3. Open **Incoming Webhooks** and switch it on.
4. Click **Add New Webhook**, choose `#node-alerts` and allow it.
5. Copy the webhook URL.

> **Warning:** the webhook URL is a secret. Never commit it or show it in screenshots.

## 2. Connect Grafana

1. Open **Alerting → Notification configuration → Contact points**.
2. Create a contact point named `Slack-Node-Alerts` with the Slack integration.
3. Paste the webhook URL, click **Test**, then **Save contact point**.

The script below also creates this contact point if it is missing.

## Alert rules

All rules are in folder `Kubernetes`, group `k8s-alerts`, checked every minute.

| Rule | Query | Fires when | Wait | Severity |
|---|---|---|---|---|
| Kubernetes-Node-Down | `kube_node_status_condition{condition="Ready",status="true"}` | below 1 | 2m | critical |
| Kubernetes-Pod-Down | `kube_pod_status_phase{phase="Failed"}` | above 0 | 1m | warning |
| Kubernetes-Pod-CrashLoop | `kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}` | above 0 | 1m | warning |

## 3. Create the rules

Save this as `alerts.py` in AWS CloudShell and run `python3 alerts.py`. It asks for the Grafana admin password, and for the webhook URL only if the contact point is missing. Neither is stored in the file.

```python
import base64, getpass, json, subprocess, time, urllib.request, urllib.error

pf = subprocess.Popen(["kubectl", "port-forward", "-n", "observability",
                       "svc/prometheus-grafana", "3300:80"], stdout=subprocess.DEVNULL)
time.sleep(4)

password = getpass.getpass("Grafana admin password: ")
auth = base64.b64encode(("admin:" + password).encode()).decode()

def api(method, path, body=None):
    req = urllib.request.Request("http://localhost:3300" + path, method=method,
        data=json.dumps(body).encode() if body else None,
        headers={"Authorization": "Basic " + auth,
                 "Content-Type": "application/json",
                 "X-Disable-Provenance": "true"})
    return json.load(urllib.request.urlopen(req))

def rule(title, query, op, value, wait, severity, nodata):
    return {"title": title, "condition": "C", "for": wait,
            "noDataState": nodata, "execErrState": "Error",
            "labels": {"severity": severity},
            "notification_settings": {"receiver": "Slack-Node-Alerts"},
            "data": [
                {"refId": "A", "datasourceUid": ds,
                 "relativeTimeRange": {"from": 600, "to": 0},
                 "model": {"refId": "A", "expr": query, "instant": True}},
                {"refId": "C", "datasourceUid": "__expr__",
                 "relativeTimeRange": {"from": 0, "to": 0},
                 "model": {"refId": "C", "type": "threshold", "expression": "A",
                           "conditions": [{"evaluator": {"type": op, "params": [value]}}]}}]}

try:
    ds = [d["uid"] for d in api("GET", "/api/datasources") if d["type"] == "prometheus"][0]
    try:
        api("POST", "/api/folders", {"uid": "kubernetes", "title": "Kubernetes"})
    except urllib.error.HTTPError as e:
        if e.code not in (409, 412):
            raise

    points = api("GET", "/api/v1/provisioning/contact-points")
    if not any(p["name"] == "Slack-Node-Alerts" for p in points):
        url = getpass.getpass("Slack webhook URL: ").strip()
        api("POST", "/api/v1/provisioning/contact-points",
            {"name": "Slack-Node-Alerts", "type": "slack", "settings": {"url": url}})

    rules = [
        rule("Kubernetes-Node-Down",
             'kube_node_status_condition{condition="Ready",status="true"}',
             "lt", 1, "2m", "critical", "NoData"),
        rule("Kubernetes-Pod-Down", 'kube_pod_status_phase{phase="Failed"}',
             "gt", 0, "1m", "warning", "NoData"),
        rule("Kubernetes-Pod-CrashLoop",
             'kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}',
             "gt", 0, "1m", "warning", "OK")]
    for r in rules:
        r.update({"folderUID": "kubernetes", "ruleGroup": "k8s-alerts", "orgID": 1})

    api("PUT", "/api/v1/provisioning/folder/kubernetes/rule-groups/k8s-alerts",
        {"title": "k8s-alerts", "folderUid": "kubernetes", "interval": 60, "rules": rules})
    print("SUCCESS: 3 alert rules created")
except urllib.error.HTTPError as e:
    print("ERROR", e.code, e.read().decode())
finally:
    pf.terminate()
```

## Testing

Create a pod that fails on purpose:

```bash
kubectl run alert-test --image=busybox --restart=Never -n observability -- sh -c "exit 1"
```

Wait 2–3 minutes for the Slack message, then delete the pod:

```bash
kubectl delete pod alert-test -n observability
```

## Results

| Check | Result |
|---|---|
| Contact point test | Message received |
| Pod-Down | Real alert received |
| Pod-Down update | One instance firing and one resolved |
| Node-Down | Rule created, not tested with a real failure |
| CrashLoop | Rule created, not tested with a real failure |

## Troubleshooting

| Problem | What to do |
|---|---|
| `receiver Slack-Node-Alerts does not exist` | Save the contact point with that exact name, or let the script create it |
| `command not found` for a `kube_` query | Run the query in Grafana, not in CloudShell |
| No Slack message | Check the rule state (Normal, Pending, Firing) and the webhook URL |
| `localhost:3000` does not open from a CloudShell port-forward | Use the Grafana load balancer address |
| Grafana link stops loading | Your IP may have changed, if the load balancer only allows your IP |

## Security and follow-up

- Keep passwords, tokens and webhook URLs out of code, chats and screenshots. Replace any that are exposed.
- Add HTTPS to Grafana before any real use.
- With default Helm settings Grafana has no persistent storage, so a restart can erase passwords, contact points and rules. Check this and add persistence.
