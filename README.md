# SimplyZee Helm Charts

Collection of my helm charts

## Setup

To add the helm repository

```bash
helm repo add simplyzee https://charts.simplyzee.dev
helm repo update
helm search repo simplyzee
```

## Charts

| Chart | What it does |
|---|---|
| [kube-arr](https://github.com/simplyzee/kube-arr) | The *arr media stack: Sonarr, Radarr, Lidarr, Bazarr, Prowlarr, Jackett and Plex, Jellyfin or Emby, with optional cloud storage and transcodes as pods |
| [kube-rclone](https://github.com/simplyzee/kube-rclone) | Mount any rclone remote on every node |
| [kube-owasp-zap](https://github.com/simplyzee/kube-owasp-zap) | OWASP ZAP security scans as Jobs or CronJobs |
| [leash](https://github.com/simplyzee/leash) | Guardrails for AI agents: per-agent egress allowlists (Cilium or NetworkPolicy), a gateway with model allowlists, token budgets and MCP tool approvals, short-lived Vault credentials, an audit trail with a Grafana dashboard, a `kubectl leash` plugin, and one kill switch |
| [whatchanged](https://github.com/simplyzee/whatchanged) | Answers "what changed?" during incidents: tracks rollouts, config, Helm, GitOps, routing, RBAC, admission, certificates and network changes plus pushed CI deploys, ranks the likely culprits, and serves it all to AI agents over MCP |

