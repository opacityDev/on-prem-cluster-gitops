# Deploying Mattermost & Bitwarden (free) on our local Kubernetes cluster

We need to set up **Mattermost** and **Bitwarden** (or the lighter compatible server **Vaultwarden**) on our on‑prem Kubernetes cluster using **Helm** and **Argo CD**. You will write the configuration yourself. This document gives you the exact topics and keywords to look up and a checklist to follow. 

---

## 0) Learn the basics first (watch list)

Please watch these in order before starting:

* **Argo CD tutorial (GitOps for Kubernetes)** — [https://www.youtube.com/watch?v=MeU5\_k9ssrs](https://www.youtube.com/watch?v=MeU5_k9ssrs)
* **Kubernetes full course / fundamentals** — [https://www.youtube.com/watch?v=X48VuDVv0do](https://www.youtube.com/watch?v=X48VuDVv0do)
* **Helm chart fundamentals** — [https://www.youtube.com/watch?v=DQk8HOVlumI](https://www.youtube.com/watch?v=DQk8HOVlumI)

> Goal: Understand Pods, Deployments, Services, Ingress, Persistent Volumes, Helm charts (values), and Argo CD’s sync/health/drift concepts.

---

## 1) Success criteria (what “done” looks like)

* Both apps reachable over **HTTPS** at friendly URLs on our LAN/domain.
* **No manual kubectl applies** after bootstrap; Argo CD continuously reconciles from Git.
* **Databases have one hot replica** and **automatic daily backups** with retention.
* **Restore tested**: we can perform a point‑in‑time or latest backup restore into a staging namespace without downtime to production.
* All secrets are **encrypted at rest in Git** or sourced from a secrets manager.
* You document **how to upgrade** versions and how to roll back.

---

## 2) High‑level architecture (concepts & keywords)

* **GitOps** with Argo CD: *Application*, *Project*, *Sync Policy (automated, prune, self-heal)*, *App of Apps pattern*.
* **Ingress**: *IngressClass = nginx*, *cert-manager*, *ClusterIssuer/Issuer*, *HTTP-01* or *DNS-01* challenge.
* **Storage**: *StorageClass*, *PersistentVolumeClaim*, choose one of: *Longhorn*, *local-path-provisioner*, *Rook Ceph* (we’ll start simple).
* **Networking**: for bare‑metal *LoadBalancer*, *MetalLB* (optional; see exposure plan below).
* **Secrets**: *SOPS (age)* or *Sealed Secrets*; alternative: *External Secrets Operator*.

### Access policy (public vs VPN)

* **Mattermost**: **Public Internet** access (HTTPS).
  Keywords: *public DNS record*, *Let’s Encrypt production issuer*, *WAF/rate limiting*, *fail2ban/ingress-nginx rate-limit annotations*, *Cloudflare/Cloudflare Tunnel (optional)*, *reverse proxy on edge firewall*.
* **Bitwarden/Vaultwarden**: **VPN‑only** access.
  Keywords: *no public DNS record*, *ingress source IP allowlist/whitelist*, *NetworkPolicy*, *firewall rules (WAN drop)*, *internal CA certificate*, *disable signups*, *admin token*, *2FA enforcement*.

---

## 3) Repo layout & workflow (no code here, just structure)

Create a single **infrastructure repo** (name it `cluster-gitops`):

* `/clusters/<env>/` (e.g., `clusters/home/`) — contains Argo CD Applications referencing each app and platform component.
* `/values/<app>/` — your Helm value files for each app.
* Automation: enable **Renovate** or similar to propose version bumps.

**Keywords**: “Argo CD Application YAML basics”, “app-of-apps”, “directory recursion”, “CreateNamespace syncOption”, “pin chart versions”.

---

## 4) Platform add‑ons you must install first

1. **ingress-nginx**
   Keywords: *ingress class name*, *TLS*, *HSTS*, *proxy body size*, *rate limiting*, *Bot mitigation*.
2. **cert-manager**
   Keywords: *CRDs*, *ClusterIssuer*, *ACME*, *HTTP-01* or *DNS-01*, *staging vs production issuer*, *separate issuers for public vs internal*.
3. **Default storage class**
   Choose one: *Longhorn* (with UI) or *local-path-provisioner* (simpler). Set it as default.
   Keywords: *storageclass.kubernetes.io/is-default-class*.
4. **Edge access pattern (choose per app)**

   * **Mattermost (Public)** — Prefer **reverse proxy on the edge gateway** (pfSense/OPNsense/Linux) that forwards HTTPS to ingress‑nginx **NodePort**; or use **Cloudflare Tunnel** to ingress.
     Keywords: *HAProxy/Nginx on edge*, *SNI routing*, *health checks*, *WAN → NodePort NAT*, *Cloudflare Tunnel connector*, *WAF*.
   * **Bitwarden (VPN‑only)** — No WAN exposure. Publish only inside the VPN.
     Keywords: *no NAT from WAN*, *internal DNS only*, *ingress whitelist source ranges*, *NetworkPolicy*, *firewall allowlist (VPN subnets only)*.
5. **(Optional) VIP solutions**
   If you want a floating virtual IP for ingress, use **kube‑vip** or **keepalived** on the VPN/public subnet as appropriate. **MetalLB** remains **optional**—use it only if you want Kubernetes `Service: LoadBalancer`.
   Keywords: *kube‑vip*, *keepalived*, *L2 ARP announce*, *MetalLB address pools*, *L2 vs BGP*.

**Recommendation for our setup**: With one public app (Mattermost) and one VPN‑only app (Bitwarden), keep it simple: **edge reverse proxy → NodePort for Mattermost**, and **VPN‑only ingress for Bitwarden**. No MetalLB required unless you specifically want `LoadBalancer` Services.

## 5) Applications

### 5.1 Mattermost (Team Edition)

* Use a **maintained Helm chart** (official or well‑maintained community).
  **Keywords**: *chart repository*, *chart version pinning*, *values overrides*, *resource requests/limits*, *readiness/liveness probes*.
* **Public exposure**: reachable from the Internet at `chat.<public-domain>`.
  **Keywords**: *public DNS A/AAAA/CNAME*, *Let’s Encrypt production issuer*, *HTTP‑01 vs DNS‑01*, *HSTS*, *TLS 1.2+*, *OCSP stapling*, *ingress-nginx rate limiting / request size limits*, *WAF on edge*, *Cloudflare proxy (optional)*.
* **Edge path**: either **edge reverse proxy → NodePort** or **Cloudflare Tunnel → ingress**.
  **Keywords**: *HAProxy SNI*, *health checks*, *SNI passthrough vs TLS termination*, *X-Forwarded-Proto/Host headers*.
* **Persistence**: PVC for uploads and state.
  **Keywords**: *PVC size*, *accessModes*, *storage class*.
* **Email (SMTP)** for invites and notifications.
  **Keywords**: *SMTP host/port/TLS*, *from address*, *secrets management*.
* **Database**: **PostgreSQL** (external).
  **Keywords**: *connection string via Secret*, *connection pool*, *timeouts*, *migration job readiness*.

### 5.2 Bitwarden (Free) — VPN‑only

* Choose **Official Bitwarden Server** (heavier) or **Vaultwarden** (lighter). Prefer **Vaultwarden + PostgreSQL** for reliable backups.
  **Keywords**: *admin token*, *disable signups*, *SMTP*, *attachments storage*, *2FA enforcement*.
* **VPN‑only exposure**: reachable only when connected to the company VPN (e.g., `vault.<internal-domain>`).
  **Keywords**: *no public DNS record*, *ingress whitelist-source-range to VPN subnets*, *NetworkPolicy default‑deny*, *firewall rules deny WAN*, *internal CA certificate*, *TLS required*.
* **Database**: Prefer **PostgreSQL** backend.
  **Keywords**: *connection string secret*, *connection pool*, *backups aligned with global DB plan*.

---

## 6) Databases: hot replicas + daily backups (non‑negotiable)

### 6.1 PostgreSQL (shared for Mattermost and optionally Vaultwarden)

Pick **one** approach and document why:

* **Postgres Operator (recommended)**
  Options: *CrunchyData PGO*, *Zalando Postgres Operator*.
  **Keywords**: *declarative cluster CR*, *primary + replica(s)*, *streaming replication*, *switchover/failover*, *PVC sizing*, *WAL archiving*, *pod anti‑affinity*, *topology spread*, *readiness probes*.
* **Helm chart with HA**
  **Keywords**: *bitnami/postgresql‑ha*, *repmgr*, *pgpool*, *synchronous\_commit*, *automatic failover*, *patroni (alt)*.

**Backups (daily)** — implement both logical and physical where possible:

* **Logical dumps**: `pg_dump` per database.
  **Keywords**: *Kubernetes CronJob*, *ServiceAccount + RBAC*, *ConfigMap for script path*, *PVC scratch space*, *compression (gzip/zstd)*, *checksum*, *upload to S3/MinIO or NFS share*.
* **Physical/incremental**: operator tooling (e.g., **pgBackRest** or **WAL‑G**).
  **Keywords**: *full + differential/incremental schedules*, *WAL shipping*, *retention policy*, *encryption at rest*, *throttling*, *bandwidth limits*.

**Backup target**

* Prefer **MinIO** (S3‑compatible) for objects.
  **Keywords**: *bucket per env*, *bucket policy/retention*, *access key/secret*, *TLS*, *versioning*, *lifecycle rules*.

**Restore drills (mandatory)**

* Restore **into a separate namespace** (e.g., `db-restore-test`) weekly/monthly.
  **Keywords**: *pgBackRest restore*, *PITR (point‑in‑time recovery)*, *bootstrap standby*, *validation query set*, *RTO/RPO recording*.

### 6.2 If using Vaultwarden with SQLite (not preferred)

* You must snapshot the **entire data directory** consistently.
  **Keywords**: *application quiescing*, *fsfreeze (if supported)*, *CSI VolumeSnapshot*, *file‑level rsync/rclone to MinIO*, *restore verification*, *downtime window*.
* Prefer **PostgreSQL backend** to simplify consistency and replication.

## 7) Secrets management

Choose one and stick to it:

* **SOPS (age)**: secrets encrypted in Git; Argo CD repo‑server decrypts at apply time.
  **Keywords**: *age keypair*, *.sops.yaml creation rules*, *CI validation*, *decryption by ArgoCD*.
* **Sealed Secrets**: controller decrypts into native Secret.
  **Keywords**: *sealedsecret controller key rotation*, *kubeseal*.
* **External Secrets Operator**: pull secrets from a backend (1Password, Vault, AWS Secrets Manager).
  **Keywords**: *ExternalSecret*, *ClusterSecretStore*, *refresh interval*, *template*.

Store **all** DB passwords, admin tokens, SMTP creds, and TLS private keys via your chosen method.

---

## 8) DNS & TLS

### Public (Mattermost)

* **Domain**: public DNS record (A/AAAA or proxied via Cloudflare).
  **Keywords**: *Let’s Encrypt production issuer*, *ACME HTTP‑01 (via ingress) or DNS‑01 (via provider API)*, *rate limits*, *certificate renewal*, *HSTS*, *A+ TLS config*.
* **Edge**: terminate TLS on the edge or at ingress (pick one and document).
  **Keywords**: *TLS termination vs passthrough*, *X‑Forwarded headers*, *real‑ip*.

### Private (Bitwarden)

* **Internal DNS only**: split‑horizon or internal zone. No public record.
  **Keywords**: *internal CA*, *cert‑manager Issuer (private)*, *CRL/OCSP if using internal PKI*.
* **Ingress restrictions**: allow only VPN subnets.
  **Keywords**: *nginx ingress whitelist‑source‑range*, *firewall allowlist*, *NetworkPolicy*.

---

## 9) Observability & alerts

* **Argo CD notifications** for sync/health/drift to Slack/Email.
  **Keywords**: *argocd-notifications*, *triggers*, *templates*.
* **App & infra monitoring** with Prometheus/Grafana.
  **Keywords**: *Prometheus Operator*, *ServiceMonitor*, *Grafana dashboards*, *alerts for Postgres replication lag*, *PVC usage thresholds*, *HTTP 5xx rates*, *ingress latency*.
* **Logs** (optional): centralized logging with Loki or ELK.
  **Keywords**: *Loki*, *Promtail*, *Elasticsearch/Kibana*, *retention policy*.

---

## 10) Security & reliability checklist

* Pod **resource requests/limits** set; **horizontal pod autoscaler** optional.
  **Keywords**: *HPA*, *CPU/memory requests*, *OOMKill*.
* **NetworkPolicies** to restrict DB access to apps only.
  **Keywords**: *egress/ingress rules*, *labels*, *default deny*.
* **Pod Security** (baseline or restricted).
  **Keywords**: *Pod Security Admission*, *securityContext*, *runAsNonRoot*.
* **Public ingress (Mattermost)** hardening:
  **Keywords**: *rate limiting*, *bot/OWASP rules (WAF)*, *allowed countries/IPs (edge)*, *HSTS*, *TLS 1.2+*.
* **Backups**: verify encryption at rest and retention; document restore time (RTO) and data loss window (RPO).
* **Upgrades & rollbacks**: write the standard operating procedure.
  **Keywords**: *chart pinning*, *CRD upgrades*, *Argo CD sync waves*, *maintenance window*.

---

## 11) Deliverables (what I expect in the PR)

1. A `README.md` in the repo root that:
   * Lists the Helm chart sources you chose (links only, no code), versions pinned, and why.
   * Explains how to add a new environment or app following the same pattern.
   * Describes the backup schedule, retention, and restore test procedure.
2. An **architecture diagram** showing: Internet/VPN → edge/VPN → ingress‑nginx → apps → PostgreSQL (primary + replica) → backups to MinIO.
3. Evidence of a **successful restore test** into a non‑prod namespace (screenshots or notes).
4. Credentials stored in our **password manager**, not in chat or plaintext.

---

## 12) Step‑by‑step checklist (no code)

* [ ] Watch the three videos above and summarize key points (1–2 paragraphs).
* [ ] Stand up **ingress‑nginx**, **cert‑manager**, and a **default StorageClass**.
* [ ] Choose edge approach for **Mattermost (Public)**: *edge reverse proxy → NodePort* **or** *Cloudflare Tunnel → ingress*. Document the decision and create the public DNS record.
* [ ] Configure **Let’s Encrypt (production)** for Mattermost and validate HTTPS from the Internet.
* [ ] Ensure **Bitwarden (VPN‑only)**: internal DNS only; ingress allowlist for VPN subnets; firewall blocks WAN access. Verify it’s unreachable from the public Internet.
* [ ] Choose and deploy a **PostgreSQL solution** with **1 primary + 1 replica**.
* [ ] Configure **daily logical dumps** and **operator‑level backups** to **MinIO** (with retention). Document restore steps.
* [ ] Deploy **Mattermost** and **Bitwarden/Vaultwarden** via Helm; set respective **Ingress + TLS**.
* [ ] Wire up **SMTP** for both apps.
* [ ] Lock down **NetworkPolicies** between apps and DB.
* [ ] Enable **Argo CD automated sync** with **prune + self‑heal**.
* [ ] Run a **restore drill** into a staging namespace and record steps.
* [ ] Add **security checks**: rate limiting for Mattermost ingress, 2FA, disable Bitwarden signups, admin token stored safely.
* [ ] Write the **operations guide** (upgrades, backups, restores, on‑call checks).

---

## 13) Notes & decisions to record as you go

* Domain used, DNS records, and TLS issuer type (public vs internal).
* Storage class chosen and default flag.
* Helm chart names, repositories, and pinned versions.
* Exact backup windows (cron expressions), retention, and bucket naming.
* Any limitations or workarounds (e.g., CRD quirks, ingress annotations).
