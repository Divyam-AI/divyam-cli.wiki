# Access Your Dashboards

## Table of Contents

- [Overview](#overview)
- [Training Dashboard](#training-dashboard)
- [A/B Dashboard](#ab-dashboard)

---

## Overview

The Divyam dashboard portal is accessible at the `/superset/welcome` path of your deployment.

For **fully managed cloud** deployments, the dashboard home is:

```
https://dashboard.divyam.ai/superset/welcome/
```

For **self-hosted** deployments, reach out to your instance admin for doman name and replace the domain with your own: 
```
http://<domain-name>/superset/welcome
```

---

## Training Dashboard

The Training Dashboard provides details about your router training runs.

- Router training run details
- Rate cards, cost, latency, and quality leaderboard
- Cost and quality comparison of router vs individual models

**Access links:**

| Deployment | URL |
|---|---|
| Fully Managed Cloud | https://dashboard.divyam.ai/superset/dashboard/training-dashboard/ |
| Self-Hosted | `http://<domain-name>/superset/dashboard/training-dashboard/` |

In case of self-hosted deployment, domain name to be provided by instance admin.

---

## A/B Dashboard

The A/B Dashboard provides details about your live traffic performance.

- Live traffic breakdown
- Traffic bucket split
- Cost, quality, and latency metrics
- Request vs routed model split

**Access links:**

| Deployment | URL |
|---|---|
| Fully Managed Cloud | https://dashboard.divyam.ai/superset/dashboard/ab_perf_dashboard_client_side/ |
| Self-Hosted | `http://<domain-name>/superset/dashboard/ab_perf_dashboard_client_side/` |

In case of self-hosted deployment, domain name to be provided by instance admin.
