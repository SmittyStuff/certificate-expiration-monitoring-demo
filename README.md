# Digital Certificate Expiration Monitoring &amp; Reporting — Demonstration

A self-contained, single-page demonstration of an **enterprise PKI/TLS
certificate expiration monitoring & reporting system** — centralizing
**discovery → inventory → scanning → tiered alerting → reporting** to cut alert
fatigue and prevent expiry-driven outages:

- **Certificate inventory** — a filterable, expandable table of sample certs
  (CN, source/host, issuer, expiry, days-to-expiry, severity tier, owner) across
  on-prem stores, IIS bindings, remote TLS endpoints, and cloud providers.
- **Discovery & scanning as code** — the same expiry checks in **PowerShell**
  (Windows cert stores + IIS bindings + remote TLS → SQL), **Python** (an
  `ssl`/`socket` scanner with de-duplication and a suppression window),
  **openssl**, and cloud discovery via the **AWS CLI (ACM)** and **az CLI
  (Key Vault)**.
- **MS SQL inventory** — the certificate table schema, 30/60/90-day reporting
  queries, and an **alert-fatigue-reduction** query (tiering + suppression of
  already-notified certs).
- **Splunk** — SPL classification, a scheduled/throttled tiered saved-search
  alert, and a dashboard panel.
- **Alert-fatigue reduction methodology** — a numbered discovery→verify process
  and a funnel visualization (raw → deduped → tiered → actioned).
- **Multi-cloud IaC** — an AWS CloudFormation (EventBridge + Lambda) ACM checker,
  an Azure Bicep Key Vault automation, and a GCP Cloud Scheduler + Function.
- **Reporting artifacts** — an Excel expiry dashboard and a certificate
  inventory CSV.

TLS certificate management practices reference **NIST SP 1800-16** and the
**CA/Browser Forum Baseline Requirements**.

## 🔗 Live demo

**https://itnet-steven-smith.github.io/certificate-expiration-monitoring-demo/**

## About

The hosts, certificates, owners, and metrics are **fictional** and included only
to demonstrate methodology and deliverables. The stated outcomes (endpoints
monitored, alert-noise reduction, lead time) are **illustrative samples**, not
verified production metrics.

## Tech

A single `index.html` — no build step, no dependencies. All styling and
interactivity (severity filter, expandable certificate rows, code tabs, inline
SVG architecture and funnel diagrams) are inline vanilla HTML/CSS/JS, so it
deploys anywhere static files are served. The illustrated stack spans
**PowerShell, Python, MS SQL, Splunk, Excel**, and multi-cloud certificate
sources (**AWS ACM, Azure Key Vault, GCP**).

## Run locally

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

Part of the portfolio of Steven Smith — Information Security Consultant.
