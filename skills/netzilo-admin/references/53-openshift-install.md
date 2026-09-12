---
id: '53'
title: Netzilo Server on OpenShift (on-premises) — Helm charts
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 80124
sections:
- id: '1'
  title: What gets deployed
  chars: 3415
- id: '2'
  title: What you need before starting
  chars: 4611
- id: '3'
  title: Choose the path
  chars: 506
- id: '4'
  title: Images
  chars: 2226
- id: '5'
  title: Cluster prerequisites
  chars: 4769
- id: '6'
  title: Install with Helm
  chars: 25840
- id: '7'
  title: Install with the Terraform module
  chars: 5186
- id: '8'
  title: Verify — every gate must pass
  chars: 3248
- id: '9'
  title: Day-2
  chars: 2535
- id: '10'
  title: Pitfalls and remedies
  chars: 10536
- id: '11'
  title: Reporting template
  chars: 815
- id: '12'
  title: Resources, quotas and capacity
  chars: 15342
---
# Netzilo Server on OpenShift (on-premises) — Helm charts

**Audience:** an AI operator installing **Netzilo Server** on a customer's own
**Red Hat OpenShift** cluster (4.x, on-premises or any infrastructure where OpenShift
runs), from the **Netzilo container images** and the **Netzilo Helm charts** the customer
gives you as a local directory. Nothing in this procedure downloads a chart; the images
come from the customer's registry or from Netzilo's public registry.

**Contract:** the same as every install (`01-server-install.md`): never invent input
values, echo the full set back (passwords masked) and get an explicit "yes" before
running anything, and report success only when every gate in §8 passes. A step that
fails is diagnosed with §10 before anything is re-run.

**Two ways, one result.** §6 installs with `helm` and `oc`/`kubectl` only. When the
customer also gives you the **Netzilo OpenShift Terraform module**, §7 does the same in
one `terraform apply`; it installs exactly the same charts with the same values. Read
§1–§5 either way: they are what both paths assume.

---

## 1. What gets deployed

Everything runs in one namespace (`netzilo` below), plus `ingress-nginx` in its own.

| Component | Chart (from the directory you are given) | Runs under SCC | Exposed |
|---|---|---|---|
| Management (REST `/api`, gRPC), with its AI-data retention CronJob | `net-management` | `restricted-v2` | through the ingress: `https://<domain>/api/`, `/management.ManagementService/`, `/ws-proxy/management` |
| Signal | `net-signal` | `restricted-v2` | through the ingress: `/signalexchange.SignalExchange/`, `/ws-proxy/signal` |
| Dashboard | `net-dashboard` | **`anyuid`** (its image runs nginx as root) | through the ingress: `https://<domain>/` |
| Zitadel (identity provider) | `net-zitadel` | `restricted-v2` | through the ingress: `/oauth/v2/`, `/oidc/v1/`, `/ui/`, `/.well-known/openid-configuration`, its APIs |
| First-install bootstrap (two Jobs) | `net-bootstrap` (installed twice) | `restricted-v2` | nothing |
| AI Assistant worker | `net-support-worker` | `restricted-v2` | inside the cluster only |
| Clientless-access gateway | `net-gateway` | `restricted-v2` | `<domain>:8443` — the **same address** as the ingress (§5.1) |
| TURN relay | `coturn` | `restricted-v2` | `<turn_domain>:3478` TCP+UDP, `:5349` (TURNS) — its own address |
| Published applications (optional) | `net-reverse-proxy` | `restricted-v2` | through the ingress: `https://*.<apps_domain>/` |
| Ingress controller | upstream `ingress-nginx` 4.15.1 | `nonroot-v2` | `<domain>:443`, `:80` |
| Postgres (`netzilo` and `zitadel` databases) | CloudNativePG `Cluster` (operator 1.30), or the customer's server | `restricted-v2` | inside the cluster |
| Redis | a small Deployment (§6.5), or the customer's server | `restricted-v2` | inside the cluster |

Each Netzilo chart directory holds `values.yaml` (Netzilo's own cloud settings) **and
`values-openshift.yaml`**, the OpenShift overlay. Every `helm` command in §6 passes the
overlay first and the install's own values file second; without the overlay the pods are
refused by OpenShift (§10).

**One replica of each Netzilo component by default.** The charts, the OpenShift overlay
and the Terraform module's `envs/onprem` deploy Management, Signal, Zitadel, the gateway,
the reverse proxy and the relay as one pod each. **Management (5.6.648 or later), Signal,
the dashboard, Zitadel, the AI Assistant worker and the ingress controller can run as
several replicas under HorizontalPodAutoscalers**: the module's `envs/autoscale` installs
that (§7.1). Management and Signal share device streams, sign-ins and the account cache
through the Redis of §6.5 and need no session affinity. With Helm alone it is an explicit
change, not a value to raise on its own: `replicas: null` on each autoscaled chart,
`NB_DISABLE_L1_CACHE=true` in Management's full `extraEnv` list, `redis.password` for
Signal (the chart refuses more than one Signal replica without it), requests on every pod,
and the ingress sized for it (`02-server-operations.md` §21). The gateway, the reverse
proxy, TURN and Redis keep sessions in memory and stay at one replica. Several replicas buy
availability, not speed for one large account (`02` §21.8). Resilience otherwise comes
from OpenShift restarting the pod, a Postgres with replicas (§6.4 `instances`) and
backups (§9.3).

**Not included:** monitoring (use OpenShift's own), Netzilo's documentation site, the AI
Gateway (`27-ai-gateway.md`).

## 2. What you need before starting

### 2.1 Inputs — ask the customer for each

| Input | Example | Notes |
|---|---|---|
| Domain | `netzilo.example.com` | the dashboard, the APIs, Zitadel and the gateway, one name |
| TURN name | `turn.netzilo.example.com` | its own DNS record and address |
| Applications domain (optional) | `apps.example.com` | only for published applications (`44-published-applications.md`) |
| TLS certificate + key (PEM, with chain) | `fullchain.pem`, `privkey.pem` | must cover the domain **and** the TURN name: `*.netzilo.example.com` plus `netzilo.example.com` |
| Applications certificate + key | `*.apps.example.com` | only with an applications domain |
| Issuing CA (PEM) | `internal-ca.pem` | required when the certificate comes from an internal CA (§10, "x509: certificate signed by unknown authority") |
| Administrator e-mail, first and last name | `admin@example.com`, Ada, Admin | the first sign-in; a password is generated (§6.1) |
| How the cluster exposes services | MetalLB pool with two addresses, or an external load balancer in front of the nodes | §5.1 |
| Postgres | in the cluster (CloudNativePG), or the customer's server: host, port, sslmode, an administrative user and password | §6.4 |
| Redis | in the cluster, or the customer's: `host:port`, password, TLS | §6.5 |
| Registry | `registry.example.com:5000/netzilo`, with a pull secret if it needs one | §4 |
| Charts directory | `/opt/netzilo/charts` | the Netzilo charts, unpacked |
| Upstream charts directory | `/opt/netzilo/upstream` | `ingress-nginx-4.15.1.tgz`, `cloudnative-pg-0.29.1.tgz`, `metallb-0.16.2.tgz` (the last two only when §5 installs them) |
| Netzilo version | `latest` or a tag | the tag of every Netzilo image |
| StorageClass | the cluster default, or a name | for Postgres, Redis and the reverse proxy |

Echo the set back with passwords masked and get a "yes".

### 2.2 Gate 0 — the cluster and the tools

```bash
oc whoami && oc auth can-i '*' '*' --all-namespaces      # cluster-admin: "yes"
oc version                                                # OpenShift 4.x
helm version                                              # 3.13 or later
oc get clusterrole system:openshift:scc:anyuid system:openshift:scc:nonroot-v2 system:openshift:scc:privileged
oc get storageclass                                       # one marked (default), or the customer names one
ls "$CHARTS"   # net-bootstrap net-dashboard net-gateway net-management net-reverse-proxy net-signal net-support-worker net-zitadel coturn
ls "$CHARTS"/*/values-openshift.yaml | wc -l              # 8 (net-bootstrap has none)
oc get nodes -l node-role.kubernetes.io/worker -o custom-columns=NAME:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory
oc adm top nodes                                          # what the nodes use now
oc get clusterresourcequota 2>/dev/null                   # OpenShift quotas spanning several projects
oc get resourcequota,limitrange -n "$NS" 2>/dev/null      # when the namespace already exists
```

`kubectl` works everywhere `oc` is written below, except `oc adm policy`, whose YAML
equivalent is given. Every check must pass; stop and report the one that does not.

**Capacity and quotas are part of this gate.** The install requests about **6.3 CPU and
9.4 GiB** in total with Helm, about **4.9 CPU and 7 GiB** with the Terraform module's
defaults (§12.1, per component). The workers' free allocatable capacity (allocatable minus
what is already requested: `oc describe node <name>`, "Allocated resources") must hold
that, plus Management's 2 CPU / 2 GiB once more for its rolling updates, on nodes of at
least 4 CPU / 8 GiB each (Management's pod alone requests 2 CPU / 2 GiB). When
a `ResourceQuota`, a `LimitRange` or a `ClusterResourceQuota` applies to the namespace,
settle it with the customer's cluster administrator **before** installing (§12.2): a
quota that is too small, or one that counts CPU limits, refuses pods halfway through the
install. Check again after §6.2 creates the namespace; an admission policy of the
cluster may add a quota to every new namespace.

### 2.3 DNS records the customer creates

| Name | Points to |
|---|---|
| `<domain>` | the ingress address (§5.1) |
| `*.<apps_domain>` | the same ingress address (only with published applications) |
| `<turn_domain>` | the TURN address |

The customer's DNS must answer `AAAA` queries for these names with an empty answer
(`NOERROR`), never `NXDOMAIN`: Alpine-based clients and tools treat an `NXDOMAIN` on
`AAAA` as "the name does not exist" even when the `A` record is there.

## 3. Choose the path

| | §6 Helm | §7 Terraform module |
|---|---|---|
| You have | the charts, `helm`, `oc` | the charts, the module, `terraform` 1.5+ |
| Secrets | generated by you into a local file (§6.1) | generated by Terraform, kept in its state (a Secret in the cluster) |
| Re-run | `helm upgrade --install` with the same files | `terraform apply` |
| Choose when | the module is not provided, or the customer wants each step visible | the module is provided: fewer chances to mistype a value |

## 4. Images

Every pod pulls one of these. With a registry mirror, each reference becomes
`<registry>/<the reference without its registry host>`: `ghcr.io/netzilo/net-management:latest`
→ `registry.example.com:5000/netzilo/netzilo/net-management:latest` for
`<registry>` = `registry.example.com:5000/netzilo`.

| Image | Used by |
|---|---|
| `ghcr.io/netzilo/net-management:<version>` | Management |
| `ghcr.io/netzilo/net-signal:<version>` | Signal |
| `ghcr.io/netzilo/net-dashboard:<version>` | Dashboard |
| `ghcr.io/netzilo/net-gateway:<version>` | Gateway |
| `ghcr.io/netzilo/net-reverse-proxy:<version>` | Reverse proxy |
| `ghcr.io/netzilo/net-support-worker:<version>` | AI Assistant worker |
| `ghcr.io/netzilo/zitadel-build:<version>` | Zitadel, the bootstrap's Zitadel steps |
| `docker.io/coturn/coturn:4.6.3-r2` | TURN |
| `docker.io/library/postgres:16.15` | the bootstrap's database step, the AI-data retention CronJob |
| `docker.io/library/redis:7.4.12` | Redis (in-cluster) |
| `registry.access.redhat.com/ubi9/python-312:9.9` | the bootstrap's script |
| `ghcr.io/cloudnative-pg/cloudnative-pg:1.30.1` | CloudNativePG operator (when §5.2 installs it) |
| `ghcr.io/cloudnative-pg/postgresql:16.15-minimal-trixie` | Postgres instances |
| `registry.k8s.io/ingress-nginx/controller:v1.15.1` | ingress controller |
| `registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.6.9` | ingress admission webhook |
| `quay.io/metallb/controller:v0.16.2`, `quay.io/metallb/speaker:v0.16.2` | MetalLB (when §5.1 installs it) |

The Netzilo images on `ghcr.io/netzilo` are public (anonymous pulls). They are built for
`linux/amd64`. Copy them to a mirror with `oc image mirror <src> <dst>` or
`skopeo copy docker://<src> docker://<dst>`. A registry that needs credentials: create a
`kubernetes.io/dockerconfigjson` Secret named `netzilo-pull` in each namespace (§6.2) and
add `imagePullSecrets: [{name: netzilo-pull}]` to every values file in §6.

Routing peers and exit nodes inside the cluster are not part of this install: they run the
client image `ghcr.io/netzilo/net-client:rootless-latest` (`linux/amd64` and `linux/arm64`),
which fits `restricted-v2` with no extra SCC (`05-client-install-and-deploy.md` §6).

## 5. Cluster prerequisites

### 5.1 How the domain and TURN are reached

The gateway listens on `8443` of **the same address** as the ingress (`443`/`80`):
browsers are sent to `<domain>:8443` by default. The gateway takes TLS connections
directly (no PROXY protocol), so it cannot sit behind the ingress controller; the two
Services share one address instead. TURN has an address of its own.

**MetalLB (the usual on-prem choice).** Install the **MetalLB Operator** from OperatorHub
(Red Hat's supported way) and create its `MetalLB` resource; or, without OperatorHub,
install it from the chart archive:

```bash
export UPSTREAM_CHARTS=/opt/netzilo/upstream     # the upstream charts directory (§2.1)
oc create namespace metallb-system
oc label namespace metallb-system pod-security.kubernetes.io/enforce=privileged pod-security.kubernetes.io/audit=privileged pod-security.kubernetes.io/warn=privileged --overwrite
oc adm policy add-scc-to-user privileged -z metallb-speaker -n metallb-system      # announces from the host network
oc adm policy add-scc-to-user nonroot-v2 -z metallb-controller -n metallb-system
helm upgrade --install metallb "$UPSTREAM_CHARTS/metallb-0.16.2.tgz" -n metallb-system --wait --timeout 10m \
  --set speaker.frr.enabled=false --set frrk8s.enabled=false
#  with a mirror add: --set controller.image.repository=<registry>/metallb/controller --set speaker.image.repository=<registry>/metallb/speaker
```

Then the pool, the same with either install. **`autoAssign: false` is required:** without
it a LoadBalancer Service that does not ask for an address (OpenShift's own router can
be one) takes the first free address of the pool, and the Netzilo Services then fail
with "address also in use".

```bash
oc apply -f - <<EOF
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata: { name: netzilo, namespace: metallb-system }
spec:
  autoAssign: false
  addresses: [ "10.0.0.200-10.0.0.201" ]       # the customer's two addresses
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata: { name: netzilo, namespace: metallb-system }
spec: { ipAddressPools: [ netzilo ] }
EOF
```

The ingress and the gateway Services carry `metallb.io/address-pool: netzilo`,
`metallb.io/allow-shared-ip: netzilo-ingress` and `metallb.io/loadBalancerIPs:
<ingress address>`, TURN carries the pool and its own address. MetalLB shares an
address only between Services with the same key **and `externalTrafficPolicy:
Cluster`**; with `Local` the second Service never gets the address. The consequence:
the ingress and the gateway see the node's address as the client's, so posture checks by
the browser's network range or location judge the node, not the user. A customer who
needs the real client address there gives the gateway its own address and DNS name and
sets each account's clientless proxy address to it (`43-clientless-access-gateway.md`).

**Another load-balancer implementation** (a vendor controller): use its own annotations
in place of the MetalLB ones in §6 (the module's `load_balancer_annotations`).

**An external load balancer in front of the nodes (F5, HAProxy, NetScaler):** set
`SERVICE_TYPE=NodePort` in §6. After the install, `oc get svc -n ingress-nginx
ingress-nginx-controller` and `oc get svc -n netzilo net-gateway-service coturn` show the
node ports; the load balancer forwards `<domain>`: `443`, `80` and `8443` to the
ingress's `https`, `http` and the gateway's node ports on every node, and `<turn_domain>`:
`3478` TCP **and UDP** and `5349` TCP to TURN's. A UDP virtual server must pass the
relay's answers back (an nginx `stream` block with `proxy_responses 0` drops them, and
TURN over UDP then hangs).

### 5.2 Postgres operator (in-cluster Postgres only)

Install **CloudNativePG** from OperatorHub (certified operator), or from the archive. The
chart's operator runs as user `10001`, which `restricted-v2` refuses; the values must
remove that user, and because Helm **merges** values with the chart's defaults, that
means setting it to `null`, not leaving it out:

```bash
export UPSTREAM_CHARTS=/opt/netzilo/upstream     # the upstream charts directory (§2.1)
oc create namespace cnpg-system
cat > cnpg-values.yaml <<EOF
containerSecurityContext: { runAsUser: null, runAsGroup: null, allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: { drop: ["ALL"] } }
podSecurityContext: { runAsNonRoot: true, seccompProfile: { type: RuntimeDefault } }
EOF
#  with a mirror add to cnpg-values.yaml: image: { repository: <registry>/cloudnative-pg/cloudnative-pg, tag: "1.30.1" }
helm upgrade --install cnpg "$UPSTREAM_CHARTS/cloudnative-pg-0.29.1.tgz" -n cnpg-system -f cnpg-values.yaml --wait --timeout 10m
```

The operator detects OpenShift and lets the SCC pick the Postgres pods' user.

## 6. Install with Helm

Run the steps in one shell, in order. The first block sets what every later block reads;
adjust it to the customer's answers from §2.1.

```bash
export NS=netzilo ING_NS=ingress-nginx
export DOMAIN=netzilo.example.com TURN_DOMAIN=turn.netzilo.example.com
export APPS_DOMAIN=                          # empty: no published applications
export TLS_CERT=fullchain.pem TLS_KEY=privkey.pem
export APPS_TLS_CERT= APPS_TLS_KEY=
export CA_BUNDLE=                            # the issuing CA's PEM when it is internal
export ADMIN_EMAIL=admin@example.com ADMIN_FIRST_NAME=Ada ADMIN_LAST_NAME=Admin
export SERVICE_TYPE=LoadBalancer             # or NodePort (§5.1)
export METALLB_POOL=netzilo INGRESS_IP=10.0.0.200 TURN_IP=10.0.0.201
export REGISTRY=                             # empty: the public registries
export NETZILO_VERSION=latest
export PKG_BASE_URL=https://pkg.netzilo.com  # or an internal mirror of the client downloads
export PG_SIZE=20Gi
export CHARTS=/opt/netzilo/charts UPSTREAM_CHARTS=/opt/netzilo/upstream
img()  { [ -n "$REGISTRY" ] && echo "$REGISTRY/${1#*/}" || echo "$1"; }   # §4's rewrite
repo() { echo "${1%:*}"; }
tag()  { echo "${1##*:}"; }
W=$PWD/netzilo-install; mkdir -p "$W"; chmod 700 "$W"
```

With `SERVICE_TYPE=NodePort`, or a load balancer other than MetalLB, leave the three
`metallb.io/...` annotation lines out of the ingress, gateway and TURN values below.

### 6.1 Secrets

Generated once and kept in `secrets.env`, readable by you only. **Keep this file** (in
the customer's vault): it holds the Zitadel masterkey, without which a database backup
cannot be used, and the first administrator's password. Never print it.

```bash
if [ ! -f "$W/secrets.env" ]; then
  umask 077
  r() { openssl rand -base64 48 | tr -d '=+/\n' | head -c "$1"; }
  cat > "$W/secrets.env" <<EOF
TURN_PASSWORD=$(r 43)
DATASTORE_KEY=$(openssl rand -base64 32)
INTERNAL_API_TOKEN=nzl_$(r 34)
SUPPORT_WORKER_TOKEN=$(r 40)
ZITADEL_MASTERKEY=$(r 32)
ZITADEL_DB_PASSWORD=$(r 32)
MSP_KEY=nzl_msp_$(r 40)
ADMIN_PASSWORD=$(r 20)Aa1-
PG_SUPERUSER_PASSWORD=$(r 32)
PG_NETZILO_PASSWORD=$(r 32)
REDIS_PASSWORD=$(r 32)
EOF
fi
source "$W/secrets.env"
```

`ZITADEL_MASTERKEY` is exactly 32 characters. `ADMIN_PASSWORD` meets Zitadel's default
policy (upper, lower, digit, symbol); the administrator must change it at the first
sign-in. `MSP_KEY` makes every tenant Enterprise (no edition limits). With the customer's
own Postgres, set `PG_SUPERUSER_PASSWORD` to its administrative user's password; with
the customer's own Redis, `REDIS_PASSWORD` to its password.

### 6.2 Namespace, certificates, the dashboard's SCC

```bash
oc create namespace "$NS" --dry-run=client -o yaml | oc apply -f -
oc -n "$NS" create secret tls netzilo-tls --cert="$TLS_CERT" --key="$TLS_KEY" --dry-run=client -o yaml | oc apply -f -
[ -n "$APPS_DOMAIN" ] && oc -n "$NS" create secret tls netzilo-apps-tls --cert="$APPS_TLS_CERT" --key="$APPS_TLS_KEY" --dry-run=client -o yaml | oc apply -f -
[ -n "$CA_BUNDLE" ] && oc -n "$NS" create configmap netzilo-ca-bundle --from-file=ca.pem="$CA_BUNDLE" --dry-run=client -o yaml | oc apply -f -
oc apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata: { name: net-dashboard, namespace: $NS }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: net-dashboard-scc-anyuid, namespace: $NS }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: "system:openshift:scc:anyuid" }
subjects: [ { kind: ServiceAccount, name: net-dashboard, namespace: $NS } ]
EOF
```

The RoleBinding is what `oc adm policy add-scc-to-user anyuid -z net-dashboard -n
netzilo` creates. A pull secret, when the registry needs one:
`oc -n "$NS" create secret generic netzilo-pull --type=kubernetes.io/dockerconfigjson
--from-file=.dockerconfigjson=pull-secret.json` (and the same in `ingress-nginx`).

### 6.3 Ingress controller

ingress-nginx terminates TLS for the domain with the customer's certificate and carries
Management's, Signal's and Zitadel's gRPC to them. The WebSocket fallbacks use
`configuration-snippet` annotations, so snippets must be allowed at risk level
`Critical`.

```bash
oc create namespace "$ING_NS" --dry-run=client -o yaml | oc apply -f -
for sa in ingress-nginx ingress-nginx-admission; do oc apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: $sa-scc-nonroot-v2, namespace: $ING_NS }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: "system:openshift:scc:nonroot-v2" }
subjects: [ { kind: ServiceAccount, name: $sa, namespace: $ING_NS } ]
EOF
done
CTRL=$(img registry.k8s.io/ingress-nginx/controller:v1.15.1)
CERTGEN=$(img registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.6.9)
cat > "$W/ingress-nginx.yaml" <<EOF
controller:
  image: { registry: "$(dirname "$(dirname "$(repo "$CTRL")")")", image: "ingress-nginx/controller", tag: "$(tag "$CTRL")", digest: "", digestChroot: "" }
  ingressClass: nginx
  ingressClassResource: { name: nginx, enabled: true, default: false }
  allowSnippetAnnotations: true
  config:
    allow-snippet-annotations: "true"
    annotations-risk-level: Critical
    proxy-body-size: 1m
    server-tokens: "false"
    ssl-protocols: TLSv1.2 TLSv1.3
    use-gzip: "true"
  extraArgs: { default-ssl-certificate: "$NS/netzilo-tls" }
  resources: { requests: { cpu: 500m, memory: 512Mi } }   # it carries every device's Management and Signal traffic
  service:
    type: $SERVICE_TYPE
    externalTrafficPolicy: Cluster
    annotations:
      metallb.io/address-pool: "$METALLB_POOL"
      metallb.io/allow-shared-ip: netzilo-ingress
      metallb.io/loadBalancerIPs: "$INGRESS_IP"
  admissionWebhooks:
    patch:
      image: { registry: "$(dirname "$(dirname "$(repo "$CERTGEN")")")", image: "ingress-nginx/kube-webhook-certgen", tag: "$(tag "$CERTGEN")", digest: "" }
    createSecretJob: { resources: { requests: { cpu: 10m, memory: 32Mi } } }
    patchWebhookJob: { resources: { requests: { cpu: 10m, memory: 32Mi } } }
EOF
helm upgrade --install ingress-nginx "$UPSTREAM_CHARTS/ingress-nginx-4.15.1.tgz" -n "$ING_NS" -f "$W/ingress-nginx.yaml" --wait --timeout 10m
INGRESS_CLUSTER_IP=$(oc -n "$ING_NS" get svc ingress-nginx-controller -o jsonpath='{.spec.clusterIP}')
```

The chart pins images by digest; `digest: ""` is required with a mirror, whose copies
can have other digests. `INGRESS_CLUSTER_IP` is used in §6.7: Management calls its
identity provider at `https://<domain>` and reaches it through this address instead of
going out to the load balancer and back (§10, "hairpin").

### 6.4 Postgres

**In the cluster (CloudNativePG):** the cluster's bootstrap creates the `netzilo`
database owned by `netzilo`, which Management connects as; Zitadel's init creates its
own database and user with the superuser.

```bash
oc -n "$NS" create secret generic netzilo-pg-superuser --type=kubernetes.io/basic-auth --from-literal=username=postgres --from-literal=password="$PG_SUPERUSER_PASSWORD" --dry-run=client -o yaml | oc apply -f -
oc -n "$NS" create secret generic netzilo-pg-netzilo --type=kubernetes.io/basic-auth --from-literal=username=netzilo --from-literal=password="$PG_NETZILO_PASSWORD" --dry-run=client -o yaml | oc apply -f -
oc apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata: { name: netzilo-pg, namespace: $NS }
spec:
  instances: 1
  imageName: $(img ghcr.io/cloudnative-pg/postgresql:16.15-minimal-trixie)
  enableSuperuserAccess: true
  superuserSecret: { name: netzilo-pg-superuser }
  bootstrap:
    initdb: { database: netzilo, owner: netzilo, secret: { name: netzilo-pg-netzilo } }
  postgresql:
    parameters: { max_connections: "300" }
  resources: { requests: { cpu: "1", memory: 2Gi }, limits: { memory: 4Gi } }   # without requests a busy node starves it
  storage: { size: $PG_SIZE }
EOF
oc -n "$NS" wait cluster/netzilo-pg --for=condition=Ready --timeout=15m
export PG_HOST=netzilo-pg-rw.$NS.svc PG_PORT=5432 PG_SSLMODE=require PG_ADMIN_USER=postgres
export PG_MGMT_USER=netzilo PG_MGMT_PASSWORD=$PG_NETZILO_PASSWORD
```

`instances: 3` adds replicas with automatic failover. `storageClass: <name>` under
`storage` picks a class other than the default.

**The customer's own Postgres (12 or later):** skip the block above and set
`PG_HOST`, `PG_PORT`, `PG_SSLMODE` (`require` unless the customer says otherwise),
`PG_ADMIN_USER` and `PG_SUPERUSER_PASSWORD` (its password) to theirs, and
`PG_MGMT_USER=$PG_ADMIN_USER PG_MGMT_PASSWORD=$PG_SUPERUSER_PASSWORD`. The administrative
user must be able to create databases and roles; the bootstrap creates `netzilo` when it
is missing and Zitadel's init creates `zitadel`. In `max_connections`, leave room for
about 220 connections (Management up to 200, Zitadel 20).

### 6.5 Redis

**In the cluster:**

```bash
oc -n "$NS" create secret generic netzilo-redis --from-literal=password="$REDIS_PASSWORD" --dry-run=client -o yaml | oc apply -f -
oc apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: netzilo-redis, namespace: $NS }
spec: { accessModes: [ReadWriteOnce], resources: { requests: { storage: 2Gi } } }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: netzilo-redis, namespace: $NS }
spec:
  replicas: 1
  strategy: { type: Recreate }
  selector: { matchLabels: { app.kubernetes.io/name: netzilo-redis } }
  template:
    metadata: { labels: { app.kubernetes.io/name: netzilo-redis } }
    spec:
      securityContext: { runAsNonRoot: true, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: redis
          image: $(img docker.io/library/redis:7.4.12)
          args: ["redis-server", "--requirepass", "\$(REDIS_PASSWORD)", "--appendonly", "yes", "--dir", "/data"]
          env:
            - { name: REDIS_PASSWORD, valueFrom: { secretKeyRef: { name: netzilo-redis, key: password } } }
            - { name: REDISCLI_AUTH, valueFrom: { secretKeyRef: { name: netzilo-redis, key: password } } }
          ports: [ { name: redis, containerPort: 6379 } ]
          readinessProbe: { exec: { command: ["redis-cli", "ping"] } }
          resources: { requests: { cpu: 100m, memory: 128Mi }, limits: { memory: 1Gi } }   # one Management replica; several: 02 §21.3
          securityContext: { allowPrivilegeEscalation: false, capabilities: { drop: ["ALL"] } }
          volumeMounts: [ { name: data, mountPath: /data } ]
      volumes: [ { name: data, persistentVolumeClaim: { claimName: netzilo-redis } } ]
---
apiVersion: v1
kind: Service
metadata: { name: netzilo-redis, namespace: $NS }
spec: { selector: { app.kubernetes.io/name: netzilo-redis }, ports: [ { name: redis, port: 6379, targetPort: redis } ] }
EOF
oc -n "$NS" rollout status deploy/netzilo-redis --timeout=10m
export REDIS_ADDR=netzilo-redis.$NS.svc:6379 REDIS_TLS=false
```

**The customer's own Redis:** set `REDIS_ADDR=<host>:<port>`, `REDIS_PASSWORD` and
`REDIS_TLS=true` when it serves TLS.

### 6.6 Zitadel and the first-install bootstrap

Three releases, in this order; each waits for the previous:

1. **`netzilo-zitadel-setup`** (chart `net-bootstrap`, `phase=zitadel-setup`): creates the
   `netzilo` database when missing, Zitadel's database and user (`zitadel init`) and its
   instance (`zitadel setup`), and keeps the PAT of Zitadel's machine user in the
   `netzilo-zitadel-pat` Secret. The PAT is valid for **one hour**.
2. **`net-zitadel`**: Zitadel itself.
3. **`netzilo-bootstrap`** (chart `net-bootstrap`, `phase=configure`): creates the
   `NETZILO` project, the `Dashboard` and `Cli` applications, Netzilo's Zitadel actions,
   the `netzilo-service-account` (Management's access to Zitadel) and the administrator;
   deletes Zitadel's own default administrator; writes the result to the **`netzilo-idp`
   Secret** (keys `dashboardClientId`, `cliClientId`, `idpClientId`, `idpClientSecret`,
   `orgId`, `projectId`, `adminEmail`); strips the PAT user's roles and deletes the PAT.

The bootstrap's Jobs are Helm hooks: Helm waits for them, and an upgrade runs them again,
which finds the work done and changes nothing. Zitadel's environment is one file,
`zitadel-env.yaml`, given to `net-zitadel` and to both bootstrap releases.

```bash
ZITADEL=$(img ghcr.io/netzilo/zitadel-build:$NETZILO_VERSION)
cat > "$W/zitadel-env.yaml" <<EOF
extraEnv:
  - { name: ZITADEL_LOG_LEVEL, value: "info" }
  - { name: ZITADEL_DATABASE_POSTGRES_HOST, value: "$PG_HOST" }
  - { name: ZITADEL_DATABASE_POSTGRES_PORT, value: "$PG_PORT" }
  - { name: ZITADEL_DATABASE_POSTGRES_DATABASE, value: "zitadel" }
  - { name: ZITADEL_DATABASE_POSTGRES_USER_USERNAME, value: "zitadel" }
  - { name: ZITADEL_DATABASE_POSTGRES_USER_SSL_MODE, value: "$PG_SSLMODE" }
  - { name: ZITADEL_DATABASE_POSTGRES_MAXOPENCONNS, value: "20" }
  - { name: ZITADEL_DATABASE_POSTGRES_MAXIDLECONNS, value: "20" }
  - { name: ZITADEL_DATABASE_POSTGRES_MAXCONNLIFETIME, value: "30m" }
  - { name: ZITADEL_DATABASE_POSTGRES_MAXCONNIDLETIME, value: "5m" }
  - { name: ZITADEL_EXTERNALSECURE, value: "true" }
  - { name: ZITADEL_TLS_ENABLED, value: "false" }
  - { name: ZITADEL_EXTERNALPORT, value: "443" }
  - { name: ZITADEL_EXTERNALDOMAIN, value: "$DOMAIN" }
  - { name: ZITADEL_LOGSTORE_ACCESS_STDOUT_ENABLED, value: "true" }
  - { name: ZITADEL_LOGSTORE_EXECUTION_STDOUT_ENABLED, value: "true" }
  - { name: ZITADEL_SYSTEMDEFAULTS_MULTIFACTORS_OTP_ISSUER, value: "Netzilo" }
  - { name: ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT, value: "0" }
  - { name: ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT, value: "0" }
  - { name: ZITADEL_CACHES_CONNECTORS_REDIS_ENABLED, value: "true" }
  - { name: ZITADEL_CACHES_CONNECTORS_REDIS_ADDR, value: "$REDIS_ADDR" }
  - { name: ZITADEL_CACHES_CONNECTORS_REDIS_ENABLETLS, value: "$REDIS_TLS" }
  - { name: ZITADEL_CACHES_INSTANCE_CONNECTOR, value: "redis" }
  - { name: ZITADEL_CACHES_MILESTONES_CONNECTOR, value: "redis" }
  - { name: ZITADEL_DEFAULTINSTANCE_LOGINPOLICY_DEFAULTREDIRECTURI, value: "https://$DOMAIN/dashboard" }
  - { name: GOMAXPROCS, value: "2" }
EOF
cat > "$W/bootstrap.yaml" <<EOF
domain: $DOMAIN
image:
  tools: $(img registry.access.redhat.com/ubi9/python-312:9.9)
  zitadel: $ZITADEL
  postgres: $(img docker.io/library/postgres:16.15)
postgres: { host: $PG_HOST, port: $PG_PORT, sslmode: $PG_SSLMODE, adminUser: $PG_ADMIN_USER }
zitadelURL: http://net-zitadel-service.$NS.svc:8080
admin: { email: "$ADMIN_EMAIL", firstName: "$ADMIN_FIRST_NAME", lastName: "$ADMIN_LAST_NAME", passwordChangeRequired: true }
secrets:
  postgresAdminPassword: "$PG_SUPERUSER_PASSWORD"
  zitadelMasterkey: "$ZITADEL_MASTERKEY"
  zitadelDbPassword: "$ZITADEL_DB_PASSWORD"
  redisPassword: "$REDIS_PASSWORD"
  adminPassword: "$ADMIN_PASSWORD"
EOF
chmod 600 "$W"/*.yaml
helm upgrade --install netzilo-zitadel-setup "$CHARTS/net-bootstrap" -n "$NS" -f "$W/zitadel-env.yaml" -f "$W/bootstrap.yaml" --set phase=zitadel-setup --timeout 30m

ZPATHS=""
# Every Zitadel API service of Zitadel 4, each ending in "/" (ingress-nginx serves a path
# without one as "<path>/", so a shorter prefix such as /zitadel. matches nothing).
for p in /zitadel.action.v2.ActionService/ /zitadel.action.v2beta.ActionService/ /zitadel.admin.v1.AdminService/ \
         /zitadel.analytics.v2beta.TelemetryService/ /zitadel.app.v2beta.AppService/ /zitadel.application.v2.ApplicationService/ \
         /zitadel.auth.v1.AuthService/ /zitadel.authorization.v2.AuthorizationService/ /zitadel.authorization.v2beta.AuthorizationService/ \
         /zitadel.feature.v2.FeatureService/ /zitadel.feature.v2beta.FeatureService/ /zitadel.idp.v2.IdentityProviderService/ \
         /zitadel.instance.v2.InstanceService/ /zitadel.instance.v2beta.InstanceService/ /zitadel.internal_permission.v2.InternalPermissionService/ \
         /zitadel.internal_permission.v2beta.InternalPermissionService/ /zitadel.management.v1.ManagementService/ /zitadel.oidc.v2.OIDCService/ \
         /zitadel.oidc.v2beta.OIDCService/ /zitadel.org.v2.OrganizationService/ /zitadel.org.v2beta.OrganizationService/ \
         /zitadel.project.v2.ProjectService/ /zitadel.project.v2beta.ProjectService/ /zitadel.resources.debug_events.v3alpha.ZITADELDebugEvents/ \
         /zitadel.resources.user.v3alpha.ZITADELUsers/ /zitadel.resources.userschema.v3alpha.ZITADELUserSchemas/ /zitadel.saml.v2.SAMLService/ \
         /zitadel.session.v2.SessionService/ /zitadel.session.v2beta.SessionService/ /zitadel.settings.v2.SettingsService/ \
         /zitadel.settings.v2beta.SettingsService/ /zitadel.system.v1.SystemService/ /zitadel.user.v2.UserService/ \
         /zitadel.user.v2beta.UserService/ /zitadel.webkey.v2.WebKeyService/ /zitadel.webkey.v2beta.WebKeyService/ \
         /.well-known/openid-configuration; do
  ZPATHS+="        - { path: $p, pathType: ImplementationSpecific, backend: { service: { name: net-zitadel-service, port: { number: 8080 } } } }"$'\n'
done
for p in /admin/v1/ /auth/v1/ /management/v1/ /system/v1/ /assets/v1/ /ui/ /oidc/v1/ /saml/v2/ /oauth/v2/ /openapi/ /debug/ /device /v2/ /v2beta/ /resources/v3alpha/; do
  ZPATHS+="        - { path: $p, pathType: Prefix, backend: { service: { name: net-zitadel-service, port: { number: 8080 } } } }"$'\n'
done
cat > "$W/zitadel.yaml" <<EOF
image: { repository: $(repo "$ZITADEL"), tag: $(tag "$ZITADEL") }
secret:
  secrets:
    ZITADEL_MASTERKEY: "$ZITADEL_MASTERKEY"
    ZITADEL_DATABASE_POSTGRES_USER_PASSWORD: "$ZITADEL_DB_PASSWORD"
    ZITADEL_CACHES_CONNECTORS_REDIS_PASSWORD: "$REDIS_PASSWORD"
ingress:
  tls: [ { secretName: netzilo-tls, hosts: ["$DOMAIN"] } ]
  hosts:
    - host: $DOMAIN
      paths:
$ZPATHS
EOF
chmod 600 "$W/zitadel.yaml"
helm upgrade --install net-zitadel "$CHARTS/net-zitadel" -n "$NS" -f "$CHARTS/net-zitadel/values-openshift.yaml" -f "$W/zitadel-env.yaml" -f "$W/zitadel.yaml" --wait --timeout 15m
helm upgrade --install netzilo-bootstrap "$CHARTS/net-bootstrap" -n "$NS" -f "$W/zitadel-env.yaml" -f "$W/bootstrap.yaml" --set phase=configure --timeout 20m

idp() { oc -n "$NS" get secret netzilo-idp -o jsonpath="{.data.$1}" | base64 -d; }
DASHBOARD_CLIENT_ID=$(idp dashboardClientId); CLI_CLIENT_ID=$(idp cliClientId)
IDP_CLIENT_ID=$(idp idpClientId); IDP_CLIENT_SECRET=$(idp idpClientSecret)
```

The bootstrap's log: `oc -n netzilo logs job/netzilo-bootstrap` ends with `Deleted
bootstrap user zitadel-admin.`, `Stored the IdP settings in secret netzilo-idp.` and
`Done.`

### 6.7 Netzilo services

```bash
nz() { local i; i=$(img "ghcr.io/netzilo/$1:$NETZILO_VERSION"); echo "{ repository: $(repo "$i"), tag: $(tag "$i") }"; }
MGMT_URL=http://net-management-service.$NS.svc:80

cat > "$W/support-worker.yaml" <<EOF
image: $(nz net-support-worker)
secret: { secrets: { SUPPORT_WORKER_TOKEN: "$SUPPORT_WORKER_TOKEN" } }
EOF
helm upgrade --install net-support-worker "$CHARTS/net-support-worker" -n "$NS" -f "$CHARTS/net-support-worker/values-openshift.yaml" -f "$W/support-worker.yaml" --wait --timeout 10m

cat > "$W/management.yaml" <<EOF
image: $(nz net-management)
resources: { requests: { cpu: "2", memory: 2Gi }, limits: { memory: 8Gi } }   # no CPU limit: a limit throttles logins
config:
  turnPassword: "$TURN_PASSWORD"
  dataStoreEncryptionKey: "$DATASTORE_KEY"
  internalApiToken: "$INTERNAL_API_TOKEN"
  idpClientSecret: "$IDP_CLIENT_SECRET"
  redisPassword: "$REDIS_PASSWORD"
onprem:
  domain: $DOMAIN
  turnDomain: $TURN_DOMAIN
  dashboardClientId: "$DASHBOARD_CLIENT_ID"
  cliClientId: "$CLI_CLIENT_ID"
  idpClientId: "$IDP_CLIENT_ID"
  redisAddr: $REDIS_ADDR
  redisTLS: $REDIS_TLS
  supportWorkerURL: http://net-support-worker-service.$NS.svc:8080
  managementURL: $MGMT_URL
secret:
  secrets:
    NETBIRD_STORE_ENGINE_POSTGRES_DSN: "host=$PG_HOST user=$PG_MGMT_USER password=$PG_MGMT_PASSWORD dbname=netzilo port=$PG_PORT sslmode=$PG_SSLMODE"
    NB_SUPPORT_WORKER_TOKEN: "$SUPPORT_WORKER_TOKEN"
    NB_SUPPORT_MANAGEMENT_URL: $MGMT_URL
    NETZILO_MSP_KEY: "$MSP_KEY"
ingress:
  tls: [ { secretName: netzilo-tls, hosts: ["$DOMAIN"] } ]
  hosts:
    - host: $DOMAIN
      paths:
        - { path: /management.ManagementService/, pathType: ImplementationSpecific, backend: { service: { name: net-management-service, port: { number: 80 } } } }
        - { path: /api/, pathType: Prefix, backend: { service: { name: net-management-service, port: { number: 80 } } } }
wsProxyIngress:
  tls: [ { secretName: netzilo-tls, hosts: ["$DOMAIN"] } ]
  hosts: ["$DOMAIN"]
hostAliases: [ { ip: "$INGRESS_CLUSTER_IP", hostnames: ["$DOMAIN"] } ]
EOF
if [ -n "$CA_BUNDLE" ]; then cat >> "$W/management.yaml" <<EOF
extraVolumes:
  - { name: data, emptyDir: {} }
  - { name: ca-bundle, configMap: { name: netzilo-ca-bundle } }
extraVolumeMounts:
  - { name: data, mountPath: /var/lib/netzilo }
  - { name: ca-bundle, mountPath: /etc/ssl/certs/netzilo-ca.pem, subPath: ca.pem, readOnly: true }
EOF
fi
chmod 600 "$W/management.yaml"
helm upgrade --install net-management "$CHARTS/net-management" -n "$NS" -f "$CHARTS/net-management/values-openshift.yaml" -f "$W/management.yaml" --wait --timeout 15m

cat > "$W/signal.yaml" <<EOF
image: $(nz net-signal)
ingress:
  tls: [ { secretName: netzilo-tls, hosts: ["$DOMAIN"] } ]
  hosts:
    - host: $DOMAIN
      paths:
        - { path: /signalexchange.SignalExchange/, pathType: ImplementationSpecific, backend: { service: { name: net-signal-service, port: { number: 10000 } } } }
wsProxyIngress:
  tls: [ { secretName: netzilo-tls, hosts: ["$DOMAIN"] } ]
  hosts: ["$DOMAIN"]
EOF
helm upgrade --install net-signal "$CHARTS/net-signal" -n "$NS" -f "$CHARTS/net-signal/values-openshift.yaml" -f "$W/signal.yaml" --wait --timeout 10m

cat > "$W/dashboard.yaml" <<EOF
image: $(nz net-dashboard)
extraEnv:
  - { name: AUTH_AUTHORITY, value: "https://$DOMAIN" }
  - { name: AUTH_CLIENT_ID, value: "$DASHBOARD_CLIENT_ID" }
  - { name: AUTH_AUDIENCE, value: "$DASHBOARD_CLIENT_ID" }
  - { name: AUTH_SUPPORTED_SCOPES, value: "openid profile email offline_access" }
  - { name: AUTH_REDIRECT_URI, value: "/nb-auth" }
  - { name: AUTH_SILENT_REDIRECT_URI, value: "/nb-silent-auth" }
  - { name: USE_AUTH0, value: "false" }
  - { name: NETBIRD_MGMT_API_ENDPOINT, value: "https://$DOMAIN" }
  - { name: NETBIRD_MGMT_GRPC_API_ENDPOINT, value: "https://$DOMAIN" }
  - { name: NETZILO_PKG_BASE_URL, value: "$PKG_BASE_URL" }
  - { name: NGINX_SSL_PORT, value: "443" }
  - { name: LETSENCRYPT_DOMAIN, value: "none" }
secret: { secrets: { NETZILO_MSP_KEY: "$MSP_KEY" } }
ingress:
  tls: [ { secretName: netzilo-tls, hosts: ["$DOMAIN"] } ]
  hosts:
    - host: $DOMAIN
      paths:
        - { path: /, pathType: Prefix, backend: { service: { name: net-dashboard-service, port: { number: 80 } } } }
EOF
chmod 600 "$W/dashboard.yaml"
helm upgrade --install net-dashboard "$CHARTS/net-dashboard" -n "$NS" -f "$CHARTS/net-dashboard/values-openshift.yaml" -f "$W/dashboard.yaml" --wait --timeout 10m

cat > "$W/gateway.yaml" <<EOF
image: $(nz net-gateway)
managementURL: $MGMT_URL
tls: { secretName: netzilo-tls }
service:
  type: $SERVICE_TYPE
  externalTrafficPolicy: Cluster
  annotations:
    metallb.io/address-pool: "$METALLB_POOL"
    metallb.io/allow-shared-ip: netzilo-ingress
    metallb.io/loadBalancerIPs: "$INGRESS_IP"
EOF
helm upgrade --install net-gateway "$CHARTS/net-gateway" -n "$NS" -f "$CHARTS/net-gateway/values-openshift.yaml" -f "$W/gateway.yaml" --wait --timeout 10m

COTURN=$(img docker.io/coturn/coturn:4.6.3-r2)
cat > "$W/coturn.yaml" <<EOF
image: { repository: $(repo "$COTURN"), tag: $(tag "$COTURN"), pullPolicy: IfNotPresent }
realm: $TURN_DOMAIN
secret: { secrets: { username: self, password: "$TURN_PASSWORD" } }
certificate: { existingSecret: netzilo-tls }
service:
  type: $SERVICE_TYPE
  externalTrafficPolicy: Cluster
  annotations:
    metallb.io/address-pool: "$METALLB_POOL"
    metallb.io/loadBalancerIPs: "$TURN_IP"
EOF
chmod 600 "$W/coturn.yaml"
helm upgrade --install coturn "$CHARTS/coturn" -n "$NS" -f "$CHARTS/coturn/values-openshift.yaml" -f "$W/coturn.yaml" --wait --timeout 10m

if [ -n "$APPS_DOMAIN" ]; then
cat > "$W/reverse-proxy.yaml" <<EOF
image: $(nz net-reverse-proxy)
managementURL: $MGMT_URL
domain: $APPS_DOMAIN
workplaceURL: https://$DOMAIN
certificate: { create: false, secretName: netzilo-apps-tls }
EOF
helm upgrade --install net-reverse-proxy "$CHARTS/net-reverse-proxy" -n "$NS" -f "$CHARTS/net-reverse-proxy/values-openshift.yaml" -f "$W/reverse-proxy.yaml" --wait --timeout 10m
fi
```

What the values mean, where they are not obvious:

- **`onprem.*` in Management** selects the self-contained `management.json` the overlay
  points at (one domain, in-cluster Zitadel, Redis and worker). TURN is announced as
  `stun:<turn_domain>:3478`, `turn:<turn_domain>:3478` (UDP) and
  `turns:<turn_domain>:5349` (TCP); Signal as `<domain>:443`.
- **The overlays** set what OpenShift needs and the cloud settings do not: no fixed user
  IDs anywhere (`restricted-v2` assigns one from the namespace's range), the
  `net.ipv4.ip_unprivileged_port_start=0` sysctl on Management and Signal (both listen on
  `:80` as an arbitrary non-root user), a writable data directory for Management, the
  dashboard's `anyuid` service account, the customer's certificate for TURN, and no
  cloud-specific annotations, identities or key vault.
- **`hostAliases`** makes `<domain>` resolve to the ingress controller's ClusterIP inside
  Management's pod only.
- **The CA bundle** is mounted into `/etc/ssl/certs`, which Management's TLS reads in
  addition to the public CAs.
- **Resources.** Each chart carries the requests of §12.1; Management's are in its values
  file above because it has no CPU limit on purpose. To give any release other values (a
  quota that counts CPU limits, a larger install), add a `resources:` line to that
  release's values file in `$W`, in Management's form, and re-run its `helm upgrade
  --install` with the same files (§12.6 says what the restart costs).

## 7. Install with the Terraform module

When the customer gives you the module, it does §5 (optionally), §6 and the secrets in
one apply. In its `envs/onprem` directory:

```bash
export KUBE_CONFIG_PATH=~/.kube/config         # the state backend's kubeconfig (oc login first)
cp terraform.tfvars.example terraform.tfvars   # then edit it with §2.1's answers
terraform init
terraform plan                                 # read it back to the customer before applying
terraform apply
terraform output -raw admin_password           # the first sign-in (changed at once)
terraform output dns_records                   # LoadBalancer mode: the A records
terraform output node_ports                    # NodePort mode: what the external load balancer forwards to
```

| Variable | Meaning |
|---|---|
| `domain`, `turn_domain`, `apps_domain` | §2.1; `turn_domain` defaults to `turn.<domain>` |
| `tls_cert_file`, `tls_key_file`, `apps_tls_*`, `ca_bundle_file` | §2.1 files |
| `admin_email`, `admin_first_name`, `admin_last_name`, `admin_password` | an empty password is generated and must be changed at the first sign-in |
| `service_type` | `LoadBalancer` or `NodePort` (§5.1) |
| `ingress_ip`, `turn_ip`, `metallb_addresses`, `install_metallb` | MetalLB; `metallb_addresses` creates the pool (with `autoAssign: false`); `install_metallb` installs MetalLB from its chart when the Operator is not used |
| `load_balancer_annotations` | annotations for another load-balancer implementation |
| `install_ingress_nginx`, `ingress_namespace` | the ingress controller |
| `postgres_mode` (`operator`/`external`), `install_cnpg_operator`, `postgres_*` | §6.4 |
| `redis_mode` (`in-cluster`/`external`), `redis_*` | §6.5 |
| `netzilo_charts_dir`, `upstream_charts_dir` | the two chart directories (§2.1); set both, so nothing is downloaded |
| `image_registry`, `image_pull_secret_file`, `netzilo_version`, `image_overrides` | §4; `terraform output -raw image_mirror_list` prints every source/target pair |
| `msp_key`, `pkg_base_url`, `l3_url`, `storage_class`, `namespace` | as in §6 |
| `management_resources` | Management's Kubernetes resources; default requests 2 CPU / 2 GiB, memory limit 8 GiB and **no CPU limit** (a 2-CPU limit throttled the server and queued every login of an account behind it, with the node's other cores idle). A cluster whose quota demands a CPU limit sets one here (§12.2) |
| `signal_resources`, `dashboard_resources`, `zitadel_resources`, `support_worker_resources`, `gateway_resources`, `reverse_proxy_resources`, `coturn_resources`, `ingress_resources`, `postgres_resources`, `redis_resources` | each component's Kubernetes resources, `{ requests = {…}, limits = {…} }`. Unset (`null`) keeps the chart's own (§12.1); Postgres then has none and the ingress controller its chart's 100m / 90Mi. Set them for a quota (§12.2) or a measured bottleneck (§12.4); each change restarts that component once (§12.6) |
| `extra_values` | more values per Netzilo release (`management`, `signal`, `dashboard`, `zitadel`, `support_worker`, `gateway`, `reverse_proxy`, `coturn`), YAML documents applied last |
| `tls_existing_secret` | a `kubernetes.io/tls` secret in the namespace, kept by cert-manager or the like, for `domain` and `turn_domain`, used instead of `tls_cert_file`/`tls_key_file` |
| `openshift` | `true` (default): OpenShift's SCC assigns pod users. `false` for other Kubernetes (AKS, EKS, DigitalOcean, k3s): the images that run as root or name their user get a numeric one, Redis runs as 999 owning its volume |

The state is a Secret in the cluster's `default` namespace (`tfstate-default-netzilo-onprem`)
and holds every generated secret: protect it like `secrets.env`. A second `terraform plan`
right after the apply must say `No changes`; anything else is §10's "plan wants to change
the namespace" or a value the customer edited by hand.

### 7.1 The autoscaling environment (`envs/autoscale`)

`envs/autoscale` beside `envs/onprem` takes every variable of the table above, installs the
same charts, and runs Management, Signal, the dashboard, Zitadel, the AI Assistant worker
and the ingress controller under HorizontalPodAutoscalers with disruption budgets
(`02-server-operations.md` §21.4 has its variables, defaults and what it sets). The same
commands, in `envs/autoscale`; its state is `tfstate-default-netzilo-autoscale`, so it is a
new install, not a change to an `envs/onprem` one. Before the apply:

- The cluster's node autoscaler is on (OpenShift: a `ClusterAutoscaler` and a
  `MachineAutoscaler` per MachineSet), and the nodes are larger than the biggest request
  (Management: 2 CPU / 4 GiB by default).
- metrics-server answers (`oc get apiservice v1beta1.metrics.k8s.io`; OpenShift has it).
  Otherwise `install_metrics_server = true`.
- With an external Postgres, `postgres_max_connections` is what the server allows; the
  apply refuses a budget that leaves a Management pod fewer than 10 connections.
- Not OpenShift: `openshift = false` and the cluster's `storage_class`.

After the apply, gate 1 of §8 shows two pods for each autoscaled component, and
`oc get hpa -A` shows a CPU percentage for each autoscaler (not `<unknown>`).

## 8. Verify — every gate must pass

```bash
oc get pods -n "$NS" -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,SCC:.metadata.annotations.openshift\\.io/scc
```

Gate 1 — every pod `Running` (the two bootstrap Jobs `Succeeded`); the SCC column shows
`anyuid` for the dashboard only and `restricted-v2` for every other Netzilo pod. Then
`oc get pods -n "$NS" -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass` (and the
same in the ingress namespace): no long-running pod is `BestEffort`, which means it
requests nothing and is the first to starve and be evicted (§12.1). A `BestEffort` Signal
or dashboard comes from charts before 1.0.1.

Gate 2 — the addresses: `oc get svc -A | grep -E 'LoadBalancer|NodePort'` shows the
ingress and `net-gateway-service` on the domain's address and `coturn` on the TURN
address (LoadBalancer mode).

Gate 3 — from a machine outside the cluster, with the customer's CA when it is internal
(`--cacert ca.pem`):

| Check | Expect |
|---|---|
| `curl -sS https://<domain>/` | the dashboard's HTML |
| `curl -s -o /dev/null -w '%{http_code}' http://<domain>/` | `308` |
| `curl -sS https://<domain>/.well-known/openid-configuration` | JSON with `"issuer":"https://<domain>"` |
| `curl -s -o /dev/null -w '%{http_code}' https://<domain>/api/users` | `401` |
| `curl -s --http2 -X POST -H 'content-type: application/grpc' --data-binary '' -D - -o /dev/null https://<domain>/management.ManagementService/GetServerKey` | a `content-type: application/grpc` header |
| the same against `/signalexchange.SignalExchange/Send` | `application/grpc` |
| `curl -s -o /dev/null -w '%{http_code}' --http1.1 -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' --max-time 5 https://<domain>/ws-proxy/management` (and `/ws-proxy/signal`) | `101` |
| `openssl s_client -connect <domain>:8443 -servername <domain>` | the customer's certificate, `Verify return code: 0` |
| `curl -s --proxy https://<domain>:8443 -o /dev/null -w '%{http_code}' http://example.com/` | `407` (the gateway wants a signed-in browser) |
| `openssl s_client -connect <turn_domain>:5349` | `Verify return code: 0` |
| `turnutils_uclient -y -c -n 3 -u self -w <TURN_PASSWORD> <turn_domain>` (and with `-t` for TCP; it ships in the coturn image) | `Total lost packets 0` |
| with published applications: `curl -s -o /dev/null -w '%{http_code}' https://x.<apps_domain>/` | `404` from the reverse proxy |

Gate 4 — sign in at `https://<domain>` as the administrator with `ADMIN_PASSWORD`;
Zitadel asks for a new password (and offers 2-factor setup, which can be skipped); the
dashboard opens on its onboarding. The tenant is Enterprise:
`oc -n netzilo exec netzilo-pg-1 -c postgres -- psql -U postgres -d netzilo -Atc "select subscription from tenants"`
prints `Enterprise` (with the customer's Postgres, run the same query there).

Gate 5 — enrol one device with a setup key (`05-client-install-and-deploy.md`): it shows
connected in Peers. A second device connects to the first.

Gate 6 — Zitadel's administrators are only Netzilo's service account and the
administrator: in Zitadel's console (`https://<domain>/ui/console`), Instance → Members.

Report with §11.

## 9. Day-2

### 9.1 Upgrade

Change `NETZILO_VERSION` (and the mirror), then re-run §6.7's `helm upgrade --install`
commands with the **same** values files (`$W`), or `terraform apply` with the new
`netzilo_version`. `net-zitadel` and both bootstrap releases upgrade the same way; the
bootstrap's re-run is a no-op. Never delete `netzilo-idp` or regenerate `secrets.env`:
a new masterkey makes Zitadel's data unreadable and new client IDs log every user out.

Charts 1.0.1 and later give Signal and the dashboard requests (500m / 1000 MiB each,
§12.1), which charts 1.0.0 did not: before upgrading from those, check that the nodes and
any quota still hold the totals of §12.1 plus one extra pod during the rollout (§12.6).

Before the upgrade, check that `net-zitadel`'s `extraEnv` in `$W` carries
`ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT` and `ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT`, both
`"0"` (§6.6). A values file written before they were added lacks them; add both, or after
the upgrade the dashboard shows user IDs instead of names for every user beyond the first
100 of an account (`03-server-troubleshooting.md` §3a). The Terraform module sets both;
pull the current module before `terraform apply`. After either path, restart Management.

Also check `net-zitadel`'s ingress paths in `$W/zitadel.yaml` against §6.6: every Zitadel
API service listed by name, plus `/v2beta/` and `/resources/v3alpha/`. A values file written
for an earlier Zitadel routes only a few services, and Zitadel 4's console then shows
`[unimplemented] HTTP 404` (`03-server-troubleshooting.md` §3b). Regenerate the `ZPATHS`
part of §6.6 into it, or `terraform apply` with the current module, which lists them.

### 9.2 Certificate renewal

Replace the `netzilo-tls` (and `netzilo-apps-tls`) Secret with the new files, as in §6.2.
The ingress picks it up at once, the gateway within 30 seconds; restart TURN
(`oc -n netzilo rollout restart deploy/coturn`) so it loads the new one.

### 9.3 Backups

Back up both databases, `netzilo` and `zitadel` (CloudNativePG: its `Backup`/
`ScheduledBackup` to object storage, or `pg_dump` of each), **and** `secrets.env` (or the
Terraform state). A restore without the same `ZITADEL_MASTERKEY` and
`DATASTORE_KEY` cannot sign anyone in and cannot read encrypted columns.

### 9.4 Uninstall

`helm uninstall` each release in reverse order of §6, `oc delete cluster netzilo-pg -n
netzilo` (deletes the database volumes), then the namespace; or `terraform destroy`. Both
are destructive: get an explicit "yes" first.

## 10. Pitfalls and remedies

| Symptom (exact text where there is one) | Cause | Remedy |
|---|---|---|
| `pods "…" is forbidden: unable to validate against any security context constraint: … runAsUser: Invalid value: 65532 (or 10001, 999, 65534): must be in the ranges: [1000…]` | a fixed user ID reached the pod: the chart's default merged with your values, or the overlay was not passed | pass `values-openshift.yaml` before your own file; for upstream charts set the fields to `null` (Helm merges maps — leaving a key out keeps the default) |
| `… fsGroup: Invalid value: []int64{65532}` | the same, for `fsGroup` | the same |
| Signal or Management: `listen tcp :80: bind: permission denied`, CrashLoopBackOff | the overlay's sysctl is missing | pass `values-openshift.yaml`; `oc get deploy net-signal -o jsonpath='{.spec.template.spec.securityContext}'` must show `net.ipv4.ip_unprivileged_port_start` |
| Dashboard pod refused by SCC, or `nginx: [emerg] … Permission denied` | its service account lacks `anyuid` | §6.2's RoleBinding; the overlay sets `serviceAccountName: net-dashboard` |
| A LoadBalancer Service stays `<pending>`; event `AllocationFailed … can't change sharing key … address also in use by openshift-ingress/router-default` | the pool auto-assigned the address to another Service | `autoAssign: false` on the pool (§5.1); the other Service releases the address |
| The gateway's Service stays `<pending>` while the ingress has the address | the two Services do not share the key, or one uses `externalTrafficPolicy: Local` | same `metallb.io/allow-shared-ip` value and `Cluster` on both |
| Management: `OpenID Provider Configuration Discovery has failed`, `failed to get login events from zitadel … dial tcp <address>:443: i/o timeout`; dashboard sign-in loops; API answers `403` to a valid session | pods cannot reliably reach the load balancer's own address (hairpin) | `hostAliases` to the ingress ClusterIP (§6.7); check: `oc -n netzilo exec deploy/net-management -- cat /etc/hosts` |
| Management: `x509: certificate signed by unknown authority` | the certificate's CA is internal and not mounted | `CA_BUNDLE` (§6.2, §6.7's `extraVolumes`) |
| Management: `GOAWAY` or the WebSocket checks return `404`/`400` | ingress-nginx rejected or ignored the `configuration-snippet` | `allow-snippet-annotations: "true"` and `annotations-risk-level: Critical` (§6.3) |
| `admission webhook "validate.nginx.ingress.kubernetes.io" denied the request: … risky annotation` | the same | the same |
| PVC `Pending`; pod event `did not have enough free storage` | the StorageClass has less free capacity than requested (LVM-based classes may keep a spare) | a smaller `PG_SIZE`/Redis size, another class, or more capacity |
| `netzilo-zitadel-setup` fails: `Postgres at … does not answer` | the database is unreachable or the admin password is wrong | `oc logs job/netzilo-zitadel-setup -c database`; fix the connection values and re-run the `helm upgrade --install` |
| `netzilo-zitadel-setup`: `Zitadel's instance exists but neither netzilo-idp nor netzilo-zitadel-pat does` | the `zitadel` database holds an install whose bootstrap never finished (or another Netzilo's) | drop the `zitadel` database (or point at an empty server) and run §6.6 again |
| `netzilo-bootstrap`: `HTTP 401` or `Zitadel not ready after 900s` | the PAT expired (more than an hour between the two bootstrap phases) or Zitadel is not reachable at `zitadelURL` | uninstall `netzilo-bootstrap`, `net-zitadel` and `netzilo-zitadel-setup`, drop the `zitadel` database, run §6.6 again |
| `netzilo-bootstrap`: `could not delete the bootstrap user zitadel-admin` | Zitadel refused the delete | read the message; the Job fails rather than leave Zitadel's default administrator; re-run after fixing |
| Helm: `Error: INSTALLATION FAILED: … timed out waiting for the condition` on a Job | the hook Job failed or is still running | `oc logs job/<release>`; the Job's last log line names the step |
| `ErrImagePull … manifest unknown` | the image is not in the mirror, or the tag differs | `image_mirror_list` / §4; `NETZILO_VERSION` matches the mirrored tag |
| Alpine-based clients: `Name does not resolve` although `nslookup` shows the `A` record | the DNS server answers `NXDOMAIN` for `AAAA` | an empty `AAAA` answer (`NOERROR`) |
| TURN over UDP hangs behind an external load balancer; TCP works | the UDP virtual server does not return the relay's answers | pass responses back (§5.1) |
| Terraform: every `plan` wants to change `annotations` on the namespaces | an older module without `ignore_changes`; applying it strips OpenShift's `openshift.io/sa.scc.*` annotations and breaks pod admission | update the module; never apply that change |
| Terraform: a local chart's change is not deployed | Helm only re-renders a local chart when its version or values change | bump the chart's `version` |
| Second replica of Management or Signal: devices on different pods cannot connect to each other, a deleted device stays connected, or the dashboard shows changes minutes late | Management older than 5.6.643; Signal without Redis (`redis.password` unset); or Management with L1 on (`NB_DISABLE_L1_CACHE` missing, often because a custom `extraEnv` replaced the chart's list) | upgrade to 5.6.648+, use `envs/autoscale` or configure as `02-server-operations.md` §21, or go back to one replica (§1) |
| Several Management replicas: admin changes return 500 under a device burst; API reads slow | every pod's writes to one large account take one lock (`… lock:account:<id> not acquired within 5s`) | expected under heavy load on one account (`02` §21.8); retry the write. One replica with L1 serves a single large account faster |
| Autoscaled Deployment drops to 1 replica at every `helm upgrade` / `terraform apply` | its chart writes `replicas:` (a fixed value, or a chart from before the change) | `replicas: null` with the current charts; `envs/autoscale` sets it |
| `oc get hpa` shows `<unknown>` and nothing scales | no metrics-server, or it cannot reach the kubelets | `install_metrics_server = true` (with `--kubelet-insecure-tls` where kubelets use self-signed certificates) |
| Pods `Pending` with `didn't trigger scale-up: … Insufficient memory` | a pod's request is larger than any node can hold, or the node pool is at its maximum | larger nodes, or a higher pool maximum (§7.1) |
| Management pods `Evicted` / `ContainerStatusUnknown`, devices see 502s under load | memory requests below real use packed pods onto one node | requests as in `02` §21.3 (Management 4 GiB without L1) |
| Management pods crash with `redis connection failed: … connection refused`; Redis `OOMKilled` | in-cluster Redis at a 1 GiB limit, filled by the reply buffers of several pods reading a large account | `redis_resources` (`envs/autoscale` default: 2 GiB requested, 6 GiB limit) |
| A few connections refused while the ingress scales down | a removed controller stops accepting before its endpoint leaves the routing | `--shutdown-grace-period=15` (`ingress_shutdown_grace_seconds`) |
| `terraform destroy` fails on `metrics-server` on DigitalOcean Kubernetes | DOKS forbids deleting RBAC named `system:*` | `terraform state rm 'module.autoscaling.helm_release.metrics_server[0]'`, then destroy again |
| Ingress controller restarting under load; dashboard and API go down while devices reconnect | one ingress-nginx pod carries all management and signal traffic and its liveness probe (1 s timeout) fails under a reconnect burst | two or more controller replicas with resource requests and a liveness timeout of several seconds (`02` §21.5) |
| `Error creating: pods "…" is forbidden: failed quota: <name>: must specify limits.cpu for: <container>` (or `requests.cpu`, `requests.memory`, `limits.memory`) in the ReplicaSet's or Job's events; the Deployment stays at 0 ready | the namespace's quota counts that resource and the container sets none; no `LimitRange` fills it in | §12.2: give that component's resources, or a `LimitRange` with defaults; the bootstrap Job's `zitadel-init`/`zitadel-setup` containers can only get them from a `LimitRange` |
| `Error creating: pods "…" is forbidden: exceeded quota: <name>, requested: requests.cpu=…, used: …, limited: …` | the quota has no room for the pod; during an upgrade the new pod is counted while the old still runs | raise the quota by the largest component's resources (Management's) above the total of §12.1 (§12.2) |
| `forbidden: maximum memory usage per Container is 4Gi, but limit is 8Gi` (or `minimum cpu usage`, `cpu max limit to request ratio`) | a `LimitRange` bounds each container: Management (8 GiB), the gateway and the reverse proxy (6 GiB) exceed it | lower that component's limit to what §12.4 measured plus margin, or have the administrator raise the `LimitRange`'s `max` (§12.2) |
| `0/N nodes are available: N Insufficient cpu` (or `memory`), pod `Pending` | no node has the pod's request free | add capacity or larger nodes (§2.2's arithmetic); never lower a request below what §12.4 measured |
| Management, Signal or the ingress slow under load while `oc adm top nodes` shows idle cores; throttling above 10% (§12.3) | a CPU limit (set by a quota's `LimitRange` default or by hand) caps the pod | remove the CPU limit, or raise it to the node's cores and the quota with it (§12.2) |
| Dashboard and API slow only while devices reconnect; the dashboard or Signal pod is `BestEffort` | charts before 1.0.1 requested nothing for Signal and the dashboard: they get only leftover CPU | upgrade the charts, or set their resources (§12.1) |
| A pod restarts with `Last State: Terminated, Reason: OOMKilled` | its memory limit is below what it uses | §12.4 row for that component |
| `helm upgrade` or `terraform apply` times out (`context deadline exceeded`, `timed out waiting for the condition`) after a resources change | the restarted component's new pod cannot be placed (capacity, quota) or does not become ready | `oc get events -n "$NS" --sort-by=.lastTimestamp`; the old pod keeps serving meanwhile; fix the cause and re-run (§12.6) |
| Dashboard console: `WebSocket connection to 'ws://localhost:41336/ws' failed`; `/nb-auth` answers `404` in the ingress log | normal: the dashboard looks for a local client, and the sign-in callback is handled in the browser | nothing |
| Management warns `TrustedPeers are configured to default value` and `TrustedHTTPProxies and TrustedHTTPProxiesCount both are configured` | the same settings as every self-hosted install | nothing |

## 11. Reporting template

```text
Netzilo on OpenShift — <domain>
Path: Helm (§6) | Terraform (§7)       Version: <tag>      Registry: <public | mirror>
Exposure: LoadBalancer (<ingress address>, <TURN address>) | NodePort behind <LB>
Postgres: CloudNativePG (<instances>) | external <host>      Redis: in-cluster | external <host>
Gates: 1 pods/SCC/no BestEffort ✔  2 addresses ✔  3 endpoints ✔  4 sign-in + Enterprise ✔  5 device ✔  6 IdP members ✔
Resources: requested <CPU> / <GiB> of <free CPU> / <free GiB>; quota: none | <name> (<what it counts>, headroom <…>); LimitRange: none | <name>
Expected concurrent devices: <n> (peak, §12.5)
DNS records: <domain> → …, <turn_domain> → …, *.<apps_domain> → …
Kept by the customer: secrets.env (or the Terraform state) — masterkey and keys inside
Open items: …
```

## 12. Resources, quotas and capacity

Use this section before an install (with §2.2), when a pod is refused or evicted, when the
service is slow under load, and before a customer adds many devices. Size by **concurrent
devices** (`02-server-operations.md` §13): devices connected at the same moment, plus one
per user with a published application or a clientless session open.

### 12.1 What each component requests

| Component | Requests (CPU / memory) | Limits | Notes |
|---|---|---|---|
| Management | 2 / 2 GiB | memory 8 GiB, **no CPU limit** | both paths; a CPU limit throttles every login of an account while the node's other cores idle |
| Management's AI-data retention (CronJob, daily) | 50m / 64 MiB | memory 256 MiB | runs for minutes |
| Signal | 500m / 1000 MiB | none | charts 1.0.1 and later; 1.0.0 requested nothing |
| Dashboard | 500m / 1000 MiB | 1 CPU / 2000 MiB | charts 1.0.1 and later; 1.0.0 requested nothing |
| Zitadel | 500m / 512 MiB | 2 CPU / 1536 MiB | |
| AI Assistant worker | 100m / 256 MiB | 1 CPU / 1 GiB | |
| Clientless gateway | 500m / 1 GiB | memory 6 GiB | for up to 1,000 sessions (`43-clientless-access-gateway.md` §10.6) |
| Reverse proxy (published applications only) | 500m / 1 GiB | memory 6 GiB | the same per user |
| TURN | 100m / 50 MiB | none | |
| Redis, in the cluster | 100m / 128 MiB | memory 1 GiB | one Management replica; several: `02` §21.3 |
| Postgres, CloudNativePG | Helm (§6.4): 1 / 2 GiB; Terraform: none unless `postgres_resources` | Helm: memory 4 GiB | measured light: under 2% of 2 vCPU on average and about 1 GB at 6,000 devices |
| ingress-nginx controller (its own namespace) | Helm (§6.3): 500m / 512 MiB; Terraform: its chart's 100m / 90 MiB unless `ingress_resources` | none | carries every device's Management and Signal traffic |
| ingress-nginx admission Jobs (install and upgrade) | Helm: 10m / 32 MiB; Terraform: none | none | run for seconds |
| Bootstrap Jobs (first install, then no-op upgrades) | 50m / 64 MiB; the `zitadel-init` and `zitadel-setup` containers: **none** | memory 512 MiB | those two take requests only from a `LimitRange` (§12.2) |

**Totals**, all components with the reverse proxy: **Helm about 5.8 CPU / 8.9 GiB in the
Netzilo namespace plus 0.5 CPU / 0.5 GiB for the ingress controller; Terraform defaults
about 4.8 CPU / 6.9 GiB plus 0.1 CPU / 90 MiB.** Without published applications subtract
0.5 CPU / 1 GiB. Every rolling update briefly runs one extra pod of the component being
replaced: keep Management's 2 CPU / 2 GiB free besides the totals.

Requests are what the scheduler reserves, not a cap: a pod without a CPU limit uses any
idle core of its node, which is what absorbs a morning or a reconnect. **A pod that
requests nothing (`BestEffort`)** is placed as if it needed nothing, gets only leftover CPU
when the node is busy, and is the first evicted or killed under memory pressure: under
load, exactly when the administrator needs the dashboard, it slows down or disappears.

### 12.2 Quotas and LimitRanges

Read what applies to the namespace:

```bash
oc describe resourcequota -n "$NS"                # Used / Hard for each counted resource
oc describe limitrange -n "$NS"                   # defaults, minimums and maximums per container
oc describe appliedclusterresourcequota -n "$NS"  # OpenShift quotas spanning several projects
```

| The namespace has | What happens to the install | What to do |
|---|---|---|
| nothing | every pod runs with §12.1's requests | nothing |
| a quota on `requests.cpu` / `requests.memory` (and `pods`) | every container must request both; the bootstrap Job's `zitadel-init` and `zitadel-setup` request nothing, so the first install fails at `netzilo-zitadel-setup` with `failed quota: … must specify requests.cpu` | a `LimitRange` with `defaultRequest` only (below); a quota of at least §12.1's totals plus Management's 2 CPU / 2 GiB for rolling updates (Helm: `requests.cpu: "8"`, `requests.memory: 11Gi`, `pods: "20"`) |
| a quota that also counts `limits.cpu` / `limits.memory` | every container must set limits; Management, Signal, the gateway, the reverse proxy, TURN, Redis, Postgres and the ingress controller have no CPU limit on purpose and are refused | first ask the administrator to count requests only for this namespace: a CPU limit makes the pod wait for CPU the node has free, and devices' logins queue behind it. If the limits stay: give every component the limits below, add `default` to the `LimitRange` for the two bootstrap containers, and a quota of at least the sum of those limits plus Management's once more |
| a `LimitRange` with `default` / `defaultRequest` | containers without their own values get them. A default CPU limit lands on every component that has none (Management, Signal, …) and throttles it; a default memory limit below a component's request is refused (`must be less than or equal to memory limit`) | set every component's resources explicitly (Helm: §6.7's `resources:` line; Terraform: §7's variables): explicit values replace the defaults |
| a `LimitRange` with `max` / `min` | a container outside the range is refused: `maximum memory usage per Container is 4Gi, but limit is 8Gi` | lower that component's limit to §12.4's measured peak plus margin, or have the administrator raise the `max` |

A `LimitRange` that only fills in missing requests (it changes nothing that sets its own):

```bash
oc apply -f - <<EOF
apiVersion: v1
kind: LimitRange
metadata: { name: netzilo-defaults, namespace: $NS }
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 50m, memory: 64Mi }
EOF
```

Where the quota counts limits too, add `default: { cpu: "1", memory: 512Mi }` beside
`defaultRequest`, and only after every component has explicit limits (otherwise that
default CPU limit lands on Management).

**Limits for a quota that demands them.** Set them per component, never below these:

| Component | CPU limit | Memory limit | Why |
|---|---|---|---|
| Management | the node's allocatable cores, at least 4 | 8 GiB | a 2-CPU limit queued logins while the node idled; a reconnect of 6,000 devices used up to 4 cores |
| Signal | 2 | 2 GiB | 16% of a core and 310 MiB at 1,500 devices arriving; a reconnect is mostly signal exchanges |
| ingress-nginx controller | 2 | 1 GiB | every device's traffic passes it |
| Clientless gateway, reverse proxy | 2 per 1,000 sessions, at least 2 | 6 GiB | about 4 MB per session (`43` §10.6) |
| TURN | 2 | 1 GiB | relays devices that cannot reach each other directly |
| Redis | 1 | 1 GiB | one Management replica |
| Postgres | 2 | 4 GiB | |
| Zitadel, dashboard, AI Assistant worker | their chart's (2, 1, 1) | their chart's | already set |

These come to about 19 CPU and 32 GiB of limits in the Netzilo namespace, which the quota
on limits must allow; limits are not usage, and a node may hold more limits than cores.

### 12.3 Measure a running install

Measure at the customer's busiest moment: the working-day arrival, or right after an
upgrade, when every device reconnects. One snapshot:

```bash
oc adm top nodes
oc adm top pods -n "$NS" --containers
oc adm top pods -n "$ING_NS"
oc get pods -n "$NS" -o custom-columns='NAME:.metadata.name,QOS:.status.qosClass,RESTARTS:.status.containerStatuses[*].restartCount,LAST:.status.containerStatuses[*].lastState.terminated.reason'
oc get events -n "$NS" --sort-by=.lastTimestamp | grep -E 'FailedScheduling|Evicted|OOMKill|FailedCreate|quota|BackOff|Unhealthy'
oc describe node <node> | sed -n '/Allocated resources/,/Events/p'   # requests and limits placed on it
```

A sample every 30 seconds over the busy period (stop with Ctrl-C), with Management's
lock waits, which show logins queuing on one account:

```bash
while sleep 30; do
  echo "== $(date -u +%T)"
  oc adm top nodes --no-headers
  oc adm top pods -n "$NS" --no-headers
  oc adm top pods -n "$ING_NS" --no-headers
  echo "lock waits: $(oc -n "$NS" logs deploy/net-management --since=30s | grep -c 'lock acquisition took')"
done | tee netzilo-load-$(date -u +%Y%m%d-%H%M).log
```

**Throttling and memory headroom** are in the OpenShift console, Observe → Metrics
(replace `netzilo` with the namespace):

```promql
# CPU used per pod, in cores; compare with its request and its node's cores
sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="netzilo",container!=""}[5m]))
# share of CPU periods throttled by a limit; above 0.1 the limit is in the way
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="netzilo"}[5m]))
  / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="netzilo"}[5m]))
# memory per pod; compare with its limit
sum by (pod) (container_memory_working_set_bytes{namespace="netzilo",container!=""})
```

Count the devices at the same moment: Peers → filter **Online** in the dashboard, or
`curl -s -H "Authorization: Token $PAT" "https://$DOMAIN/api/peers" | jq '[.[] | select(.connected)] | length'`.
Management's own signs of load are in `03-server-troubleshooting.md` §5 (lock waits,
`High DB connection pool utilization`, the sync limiter).

### 12.4 Read the measurements, then remedy

| What you see | What it means | Remedy |
|---|---|---|
| Management near its node's cores during the morning or a reconnect; logins slow; lock-wait lines | the node is too small for the peak | a larger node, or one where Management has few neighbours (raise its request so the scheduler places it alone); size by §12.5 |
| Throttled share above 0.1 on Management, Signal or the ingress while the node has idle cores | a CPU limit caps it | remove the limit, or raise it to the node's cores (and the quota with it, §12.2) |
| A pod `OOMKilled` (`LAST` column) | its memory limit is below its peak | raise the limit above the measured peak with a margin. Management normally holds 0.7–3 GiB: a climb towards 8 GiB is an escalation (heap profile, `03` §5). Gateway and reverse proxy: about 4 MB per session |
| Pods `Evicted`, node `MemoryPressure` | memory requests below real use let the scheduler crowd a node | set each component's memory request near its measured peak; no `BestEffort` pods |
| `FailedScheduling … Insufficient cpu/memory`, pod `Pending` | no node has the request free | add nodes or larger nodes; keep requests at measured values |
| `FailedCreate … exceeded quota` | the quota has no room, often for an upgrade's extra pod | raise the quota (§12.2) |
| `FailedCreate … must specify …` | a quota and a container without that value | §12.2 |
| The ingress controller restarts (`Unhealthy` liveness) during a reconnect; dashboard and API drop | one busy controller with the chart's 1-second probe | two replicas with requests and a 5-second probe timeout (`02` §21.5) |
| The dashboard or API slow only under load; dashboard or Signal `BestEffort` | they get only leftover CPU | charts 1.0.1 or explicit requests (§12.1) |
| Postgres CPU high, or Management logs `High DB connection pool utilization: 100.0%` | the database or its connections are the limit | Postgres requests (§12.1); connections: `02` §24.4, §21.3 |
| Redis `OOMKilled`; Management cannot start (`redis connection failed`) | Redis memory too small for several Management replicas | `02` §21.3 (2 GiB requested, 6 GiB limit) |
| Every pod well below its requests, nodes idle, devices still slow | not a resource problem | `03` §5 (lock waits, policies that make every device reach every other) and `11-connectivity-diagnosis.md` |

### 12.5 Reference figures on Kubernetes

Measured on Netzilo Cloud (AKS) in December 2026: one Management pod with its cache
(Management 5.9.810 on 2026-12-14), two 4-vCPU worker nodes (Standard_D4s_v7), Postgres
and Redis as managed services, ingress-nginx with two replicas. Real Linux clients in
teams of 25 plus 10 shared servers every team reaches, arriving gradually as people do
in the morning.

| | 1,510 real devices, over 16.5 minutes (2026-12-14) | 2,010 devices: 1,010 real over 15 minutes, 1,000 simulated in 2 minutes (2026-12-07) |
|---|---|---|
| Management CPU, arriving: average / peak | 23% / **43% of one core** | peak 45% |
| Management CPU, steady | **8–9% of one core** | about 10% |
| Management memory | 678 MiB peak arriving, 690 MiB steady | about 0.8 GB |
| Signal, peak | 16% of a core, 310 MiB | 13% |
| ingress-nginx, both pods, peak | 17% of a core, 536 MiB | 16% |
| Nodes, peak / steady | 13% and 22% / 7–9% | 10–14% / 5–6% |
| Logins failed, restarts | none | none |

Policy changes with 1,510 devices connected: the API answered in under a second; each
change reached every affected device within 33 seconds (median 10–19 s: the next 30-second
sync); Management peaked at 16–27% of a core; devices whose access did not change received
nothing.

How to use the figures:

- **A gradual morning costs little**: well under half a core for Management at 1,500
  devices. Plan capacity for the **simultaneous reconnect** (after an upgrade, a node
  failure or an outage): the single-server measurements of `02` §13 are its upper bound,
  where Management used up to 4 cores at 6,000 devices and the HTTPS front door 1.5–3.8
  cores (on Kubernetes that front door is the ingress controller, which used far less).
- **Free capacity to plan for:** §12.1's totals at all times, plus on Management's node
  the cores of `02` §13's server size for the expected concurrent devices (about 2 up to
  3,000 devices, 4 up to 6,000), and on the ingress controllers 1–2 cores for a reconnect.
- **Memory is not the limit**: Management stayed under 1 GB at 1,500 devices here and
  under 3 GB at 6,000 devices on a single server.
- **Several Management replicas** add availability, not capacity for one large account
  (`02` §21.8).
- Faster dedicated cores (these nodes) do better than shared virtual cores.

### 12.6 Changing resources on a running install

Each change restarts that component once, as a rolling update: the new pod starts, then
the old one stops. Check first that one more pod of it fits (free node capacity, quota
headroom): otherwise the new pod stays `Pending`, the old one keeps serving, and `helm` or
`terraform apply` times out after 10–15 minutes.

| Component | What users notice while it restarts |
|---|---|
| Management | devices reconnect to the new pod within seconds; tunnels stay up; API calls during its 20-second drain may fail once and succeed on retry |
| Signal | devices reconnect within seconds; existing tunnels stay up; new connections wait those seconds |
| Dashboard | a second or two of `502` |
| Zitadel | sign-ins pause until it is ready |
| Clientless gateway, reverse proxy | browser sessions end (they live in the pod); users sign in again |
| TURN | relayed connections re-establish |
| Redis (`Recreate`) | writes wait until it is back (`02` §21.7) |
| Postgres | CloudNativePG restarts the instances; with one instance the database is down for that time: plan a maintenance window |

- **Helm:** add or change the `resources:` line in that release's values file (`$W`) and
  re-run its `helm upgrade --install` with the same files (§6).
- **Terraform:** set the component's variable (§7) and `terraform apply`. A change inside
  a chart directory (new chart defaults) reaches an existing install only when that
  chart's `version` changed (§10).
- **After:** §8's gate 1 and a §12.3 snapshot, compared with the one before.
