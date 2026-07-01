# AKS + Application Gateway for Containers: HTTPS with Key Vault certificates

A repeatable, command-line walkthrough that stands up **Azure Kubernetes Service (AKS)** with
**Application Gateway for Containers (AGC)** as the ingress, terminating **HTTPS** using a TLS
certificate that is **stored in Azure Key Vault** and synced into the cluster by the
**External Secrets Operator (ESO)**.

It also demonstrates a clean **platform vs. application ownership split** using the Kubernetes
Gateway API: a shared, platform-owned Gateway that application teams attach to with their own
`HTTPRoute` resources.

> Everything here is provisioned with the Azure CLI, `kubectl` and `helm`. There is no
> Bicep/Terraform — the goal is a transparent, easy-to-follow walkthrough you can copy/paste.

---

## Why this pattern?

When using AGC's Gateway API, an HTTPS listener **must** reference a **Kubernetes Secret** via
`certificateRefs`. AGC **cannot** reference a certificate directly from Key Vault, and the
[Secret Store CSI driver is not supported](https://learn.microsoft.com/azure/application-gateway/for-containers/how-to-ssl-offloading-gateway-api)
for the AGC listener certificate (AGC's data plane runs outside the cluster, so nothing mounts
the certificate volume).

The supported way to keep Key Vault as the **source of truth** is to **sync** the certificate into
a native `kubernetes.io/tls` secret. This demo uses the **External Secrets Operator** to do that,
authenticating to Key Vault with **workload identity** (no secrets stored in the cluster). ESO
reconciles the secret continuously, so certificate rotation in Key Vault flows through
automatically — no pod restarts.

---

## Architecture

```
                          Azure                                     Kubernetes (AKS)
  ┌───────────────────────────────────────────┐     ┌──────────────────────────────────────────┐
  │  Key Vault (cert: demo-tls)                │     │  platform-ingress ns (platform-owned)     │
  │        │ workload identity (id-eso)        │     │   ┌────────────────────────────────────┐  │
  │        ▼                                    │◄────┼───│ External Secrets Operator          │  │
  │  ClusterSecretStore reads cert ────────────┼─────┼──▶│  → demo-tls-secret (kubernetes.io/tls)│ │
  │                                             │     │   │  → Gateway (HTTP :80 / HTTPS :443)  │  │
  │  App Gateway for Containers (BYO)           │◄────┼───│     certificateRefs: demo-tls-secret│  │
  │   frontend + association + /24 subnet       │     │   └────────────────────────────────────┘  │
  └───────────────────────────────────────────┘     │                    ▲                        │
                    ▲                                 │        parentRefs  │ (cross-namespace)      │
             HTTPS  │ :443                            │   ┌────────────────┴───────────────────┐   │
        internet / users                             │   │ demo-app ns (application-owned)     │   │
                                                      │   │  HTTPRoute → Service → Deployment   │   │
                                                      │   └─────────────────────────────────────┘  │
                                                      └──────────────────────────────────────────┘
```

**Reference chain:** `AGC ◄─ Gateway ─▶ GatewayClass ─▶ ALB Controller`, and
`HTTPRoute ─parentRefs▶ Gateway ─▶ Service ─▶ Deployment`.

---

## Ownership model

| Component | Owner |
|-----------|-------|
| VNet, delegated subnet, AKS, AGC, Key Vault, managed identities + role assignments | **Platform** |
| ALB Controller, `GatewayClass`, shared `Gateway`, ESO + `ClusterSecretStore` + `ExternalSecret`, `demo-tls-secret` | **Platform** |
| `HTTPRoute`, `Service`, `Deployment` (the application workload) | **Application team** |

Rule of thumb: **anything cluster-scoped, shared, or that grants Azure permissions is
platform-owned; anything namespaced and app-specific is application-owned.** The shared `Gateway`
is the seam — the platform provisions it and application teams attach routes across namespaces.

---

## Prerequisites

- An Azure subscription where you can create AKS (see the capacity note below).
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) 2.60+
- [`kubectl`](https://kubernetes.io/docs/tasks/tools/) and [`helm`](https://helm.sh/docs/intro/install/) 3.8+
- The Azure CLI `alb` extension and the required resource providers:

```bash
az extension add --name alb

az provider register --namespace Microsoft.ContainerService
az provider register --namespace Microsoft.Network
az provider register --namespace Microsoft.ServiceNetworking   # Application Gateway for Containers
az provider register --namespace Microsoft.KeyVault
az provider register --namespace Microsoft.ManagedIdentity
```

> **Shell:** commands are written for `bash` (Azure Cloud Shell, WSL, macOS/Linux, or Git Bash on
> Windows). PowerShell users can adapt the variable syntax (`$env:VAR`) or run in Cloud Shell.

> **⚠️ Compute capacity:** AGC is only available in
> [certain regions](https://learn.microsoft.com/azure/application-gateway/for-containers/overview#supported-regions).
> Some subscriptions/regions also refuse specific VM SKUs with `SkuNotAvailable / Capacity
> Restrictions`. Before you build, validate that your chosen region + node SKU are available:
> ```bash
> az vm create -g <any-rg> -n cap-probe --image Ubuntu2204 \
>   --size Standard_D2s_v5 --generate-ssh-keys --public-ip-address '""' --validate
> ```
> If it fails on capacity, pick another AGC-supported region or SKU. This demo was validated in
> **Sweden Central** with `Standard_D2s_v5`.

---

## Variables

```bash
# --- edit these ---
export SUBSCRIPTION_ID="<your-subscription-id>"
export LOCATION="swedencentral"                 # an AGC-supported region with compute capacity
export NODE_SKU="Standard_D2s_v5"

# --- names (safe to leave as-is) ---
export RG="rg-aks-agc-demo"
export VNET="vnet-demo"
export AKS="aks-demo"
export AGC="agc-demo"
export FRONTEND_NAME="fe-demo"
export KV="kv-demo-$RANDOM"                      # Key Vault names must be globally unique
export CERT_NAME="demo-tls"

az account set --subscription "$SUBSCRIPTION_ID"
export TENANT_ID="$(az account show --query tenantId -o tsv)"
```

---

## Step 1 — Network foundation

AGC requires a dedicated subnet (at least `/24`) delegated to
`Microsoft.ServiceNetworking/trafficControllers`.

```bash
az group create -n "$RG" -l "$LOCATION"

az network vnet create -g "$RG" -n "$VNET" --address-prefixes 10.0.0.0/16 \
  --subnet-name snet-aks --subnet-prefixes 10.0.0.0/24

az network vnet subnet create -g "$RG" --vnet-name "$VNET" -n snet-alb \
  --address-prefixes 10.0.4.0/24 \
  --delegations Microsoft.ServiceNetworking/trafficControllers

export AKS_SUBNET_ID="$(az network vnet subnet show -g "$RG" --vnet-name "$VNET" -n snet-aks --query id -o tsv)"
export ALB_SUBNET_ID="$(az network vnet subnet show -g "$RG" --vnet-name "$VNET" -n snet-alb --query id -o tsv)"
```

---

## Step 2 — AKS cluster (Azure CNI Overlay, OIDC + Workload Identity)

```bash
az aks create -g "$RG" -n "$AKS" -l "$LOCATION" \
  --network-plugin azure --network-plugin-mode overlay --pod-cidr 192.168.0.0/16 \
  --service-cidr 172.16.0.0/16 --dns-service-ip 172.16.0.10 \
  --vnet-subnet-id "$AKS_SUBNET_ID" \
  --enable-oidc-issuer --enable-workload-identity \
  --node-count 2 --node-vm-size "$NODE_SKU" \
  --generate-ssh-key

az aks get-credentials -g "$RG" -n "$AKS" --overwrite-existing

export OIDC_ISSUER="$(az aks show -g "$RG" -n "$AKS" --query oidcIssuerProfile.issuerUrl -o tsv)"
export NODE_RG="$(az aks show -g "$RG" -n "$AKS" --query nodeResourceGroup -o tsv)"
```

> **Why `--service-cidr 172.16.0.0/16`?** The default service CIDR is `10.0.0.0/16`, which overlaps
> the node subnet (`10.0.0.0/24`) and fails with `ServiceCidrOverlapExistingSubnetsCidr`. Use a
> non-overlapping range. The overlay pod CIDR (`192.168.0.0/16`) is independent.

---

## Step 3 — ALB Controller identity, roles and federated credential

The ALB Controller runs in the cluster and programs AGC in Azure. In the BYO model it uses a
user-assigned managed identity federated to its Kubernetes service account.

```bash
az identity create -g "$RG" -n id-alb-controller
export ALB_CLIENT_ID="$(az identity show -g "$RG" -n id-alb-controller --query clientId -o tsv)"
ALB_PRINCIPAL_ID="$(az identity show -g "$RG" -n id-alb-controller --query principalId -o tsv)"

sleep 45   # allow the identity to replicate in Entra ID before assigning roles

RG_ID="$(az group show -n "$RG" --query id -o tsv)"
NODE_RG_ID="$(az group show -n "$NODE_RG" --query id -o tsv)"

# Reader on the AKS node resource group
az role assignment create --assignee-object-id "$ALB_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "acdd72a7-3385-48ef-bd42-f606fba81ae7" --scope "$NODE_RG_ID"
# AppGw for Containers Configuration Manager on the RG that holds the AGC resource
az role assignment create --assignee-object-id "$ALB_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "fbc52c3f-28ad-4303-a892-8a056630b8f1" --scope "$RG_ID"
# Network Contributor on the delegated ALB subnet (for the subnet join)
az role assignment create --assignee-object-id "$ALB_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "4d97b98b-1d4f-4787-a291-c67834d212e7" --scope "$ALB_SUBNET_ID"

az identity federated-credential create --name alb-fedcred \
  --identity-name id-alb-controller -g "$RG" \
  --issuer "$OIDC_ISSUER" \
  --subject "system:serviceaccount:azure-alb-system:alb-controller-sa"
```

---

## Step 4 — Install the ALB Controller (Helm)

```bash
helm install alb-controller oci://mcr.microsoft.com/application-lb/charts/alb-controller \
  --namespace azure-alb-system --create-namespace \
  --version 1.11.1 \
  --set albController.namespace=azure-alb-system \
  --set albController.podIdentity.clientID="$ALB_CLIENT_ID"

# Verify
kubectl get pods -n azure-alb-system                       # two alb-controller pods Running
kubectl get gatewayclass azure-alb-external -o jsonpath='{.status.conditions[0].reason}{"\n"}'  # Accepted
```

> Use a current chart version. `1.11.1` is verified here. Avoid `1.7.9` — that chart ships a broken
> `values.schema.json` and `helm install` fails with a JSON-pointer schema error.

---

## Step 5 — Create the AGC resource, frontend and association (BYO)

```bash
az network alb create -g "$RG" -n "$AGC"
az network alb frontend create -g "$RG" -n "$FRONTEND_NAME" --alb-name "$AGC"

# The association binds AGC to the delegated subnet (takes ~5 minutes)
az network alb association create -g "$RG" -n assoc-demo --alb-name "$AGC" --subnet "$ALB_SUBNET_ID"

export AGC_RESOURCE_ID="$(az network alb show -g "$RG" -n "$AGC" --query id -o tsv)"
export AGC_FQDN="$(az network alb frontend show -g "$RG" -n "$FRONTEND_NAME" --alb-name "$AGC" --query fqdn -o tsv)"
echo "AGC resource id: $AGC_RESOURCE_ID"
echo "AGC frontend FQDN: $AGC_FQDN"
```

---

## Step 6 — Key Vault and a self-signed certificate

```bash
az keyvault create -g "$RG" -n "$KV" -l "$LOCATION" --enable-rbac-authorization true

# Grant yourself permission to create the certificate
ME_ID="$(az ad signed-in-user show --query id -o tsv)"
KV_ID="$(az keyvault show -g "$RG" -n "$KV" --query id -o tsv)"
az role assignment create --assignee-object-id "$ME_ID" --assignee-principal-type User \
  --role "Key Vault Administrator" --scope "$KV_ID"

# Create the self-signed certificate (PFX-backed; policy in manifests/cert-policy.json)
sleep 20   # allow the role assignment to propagate
az keyvault certificate create --vault-name "$KV" -n "$CERT_NAME" -p @manifests/cert-policy.json

export KEY_VAULT_URL="$(az keyvault show -g "$RG" -n "$KV" --query properties.vaultUri -o tsv)"
```

> The certificate common name in `manifests/cert-policy.json` is `demo-app.example.com`, matching
> the hostname used by the demo `HTTPRoute`. Change both if you use a real DNS name.

---

## Step 7 — External Secrets Operator: identity and install

```bash
# Managed identity ESO uses to read the certificate from Key Vault
az identity create -g "$RG" -n id-eso
export ESO_CLIENT_ID="$(az identity show -g "$RG" -n id-eso --query clientId -o tsv)"
ESO_PRINCIPAL_ID="$(az identity show -g "$RG" -n id-eso --query principalId -o tsv)"

sleep 45   # replication

# Key Vault Secrets User (the cert private key is read via the backing secret)
az role assignment create --assignee-object-id "$ESO_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "4633458b-17de-408a-b874-0445c86b69e6" --scope "$KV_ID"

# Federate the service account that the ClusterSecretStore runs as
az identity federated-credential create --name eso-fedcred \
  --identity-name id-eso -g "$RG" \
  --issuer "$OIDC_ISSUER" \
  --subject "system:serviceaccount:external-secrets:eso-kv-sa"

# Install ESO
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets --create-namespace \
  --set installCRDs=true

# Create the platform-ingress namespace and the workload-identity service account
kubectl create namespace platform-ingress
envsubst < manifests/01-eso-serviceaccount.yaml | kubectl apply -f -
```

> No `envsubst`? Substitute `${ESO_CLIENT_ID}` in the file by hand, or use:
> `sed "s|\${ESO_CLIENT_ID}|$ESO_CLIENT_ID|" manifests/01-eso-serviceaccount.yaml | kubectl apply -f -`

---

## Step 8 — Sync the certificate into a `kubernetes.io/tls` secret

```bash
envsubst < manifests/02-clustersecretstore.yaml | kubectl apply -f -
kubectl apply -f manifests/03-externalsecret.yaml

# Verify (may take a few seconds to reconcile)
kubectl get clustersecretstore azure-kv -o jsonpath='{.status.conditions[0].reason}{"\n"}'   # Valid
kubectl get externalsecret demo-tls -n platform-ingress                                      # SecretSynced
kubectl get secret demo-tls-secret -n platform-ingress -o jsonpath='{.type}{"\n"}'           # kubernetes.io/tls
```

See [Troubleshooting](#troubleshooting) if the store isn't `Valid` or the secret doesn't appear —
the two most common issues (missing `tenantId` and the PFX template functions) are covered there.

---

## Step 9 — Deploy the shared Gateway (HTTP + HTTPS)

```bash
envsubst < manifests/04-gateway.yaml | kubectl apply -f -

# Wait for the Gateway to be programmed (~2-3 minutes), then read its status + FQDN
kubectl get gateway demo-gateway -n platform-ingress \
  -o jsonpath='Programmed={.status.conditions[?(@.type=="Programmed")].status} FQDN={.status.addresses[0].value}{"\n"}'
```

---

## Step 10 — Deploy the demo application and route

```bash
kubectl apply -f manifests/05-demo-app.yaml

# Both listeners and the route should report programmed
kubectl get gateway demo-gateway -n platform-ingress \
  -o jsonpath='{range .status.listeners[*]}{.name}={.conditions[?(@.type=="Programmed")].status} {end}{"\n"}'
kubectl get httproute demo-app-route -n demo-app \
  -o jsonpath='Accepted={.status.parents[0].conditions[?(@.type=="Accepted")].status}{"\n"}'
```

---

## Step 11 — Validate end-to-end

```bash
FQDN="$(kubectl get gateway demo-gateway -n platform-ingress -o jsonpath='{.status.addresses[0].value}')"
FQDN_IP="$(dig +short "$FQDN" | head -n1)"

# HTTPS through AGC, using the Key Vault certificate (-k because it is self-signed)
curl -k --resolve demo-app.example.com:443:"$FQDN_IP" https://demo-app.example.com

# Confirm the served certificate is the one from Key Vault
echo | openssl s_client -connect "$FQDN_IP":443 -servername demo-app.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
# Expect: subject=CN=demo-app.example.com
```

A `200` response and a certificate subject of `CN=demo-app.example.com` confirm the full chain:
**Key Vault → ESO → `demo-tls-secret` → Gateway HTTPS listener → AGC → pod.**

---

## Cleanup

```bash
az group delete -n "$RG" --yes --no-wait
```

The AGC frontend/association are children of the resource group and are removed with it.

---

## Troubleshooting

**`ClusterSecretStore` stuck `InvalidProviderConfig` / "missing tenantID in store config".**
The `azurekv` provider in `WorkloadIdentity` mode requires an explicit `tenantId` in the store
spec. It is included in `manifests/02-clustersecretstore.yaml` — make sure `${TENANT_ID}` was
substituted.

**`ExternalSecret` error: `function "base64decode"`/`"pkcs12certChain"` not defined.**
The template functions are [Sprig](https://masterminds.github.io/sprig/) names: use `b64dec`,
`pkcs12cert`, `pkcs12key`. The older doc names don't exist in current ESO.

**`ExternalSecret` error: `asn1: structure error: tags don't match`.**
A Key Vault *certificate* is returned via its backing secret as a **base64-encoded PFX**. You must
`b64dec` it before `pkcs12cert`/`pkcs12key` (as in `manifests/03-externalsecret.yaml`).

**`helm install` for the ALB Controller fails with a JSON-pointer / schema error.**
Chart `1.7.9` has a broken schema. Use a current version (e.g. `1.11.1`).

**`az aks create` fails with `ServiceCidrOverlapExistingSubnetsCidr`.**
The default service CIDR overlaps the node subnet. Pass a non-overlapping
`--service-cidr`/`--dns-service-ip` (see Step 2).

**`az aks create` fails with `SkuNotAvailable` / `Capacity Restrictions`.**
Your subscription/region can't provision that VM SKU. Try another AGC-supported region or SKU;
validate first with `az vm create ... --validate` (see Prerequisites).

**Gateway never becomes `Programmed`.**
Check the ALB Controller logs: `kubectl logs -n azure-alb-system -l app=alb-controller`. Confirm
the three role assignments in Step 3 and the federated credential subject
(`system:serviceaccount:azure-alb-system:alb-controller-sa`) are correct.

---

## Reference: built-in role definition IDs

| Role | GUID |
|------|------|
| Reader | `acdd72a7-3385-48ef-bd42-f606fba81ae7` |
| AppGw for Containers Configuration Manager | `fbc52c3f-28ad-4303-a892-8a056630b8f1` |
| Network Contributor | `4d97b98b-1d4f-4787-a291-c67834d212e7` |
| Key Vault Secrets User | `4633458b-17de-408a-b874-0445c86b69e6` |

## References

- [Application Gateway for Containers overview](https://learn.microsoft.com/azure/application-gateway/for-containers/overview)
- [ALB Controller (Helm) quickstart](https://learn.microsoft.com/azure/application-gateway/for-containers/quickstart-deploy-application-gateway-for-containers-alb-controller-helm)
- [AGC SSL offloading (Gateway API)](https://learn.microsoft.com/azure/application-gateway/for-containers/how-to-ssl-offloading-gateway-api)
- [External Secrets Operator — Azure Key Vault provider](https://external-secrets.io/latest/provider/azure-key-vault/)
- [AKS workload identity](https://learn.microsoft.com/azure/aks/workload-identity-overview)
