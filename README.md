# Lab 03 · Modernizing to PaaS & Securing Secrets

> **Azure Cloud Lab Series · Lab 03**
> I replaced a self-managed database VM with Azure SQL Database, stored the credentials in Azure Key Vault, and had the web server read them with a Managed Identity. No password lives in code.

---

## 📌 Table of Contents
- [Video Walkthrough](#-video-walkthrough)
- [Executive Summary](#-executive-summary)
- [Architecture](#-architecture)
- [How a Request Flows](#-how-a-request-flows)
- [Build Walkthrough](#-build-walkthrough)
- [Reproduce This Lab (Azure CLI)](#-reproduce-this-lab-azure-cli)
- [Access Model](#-access-model)
- [Resource Inventory](#-resource-inventory)
- [Lab vs. Production](#-lab-vs-production)
- [Troubleshooting](#-troubleshooting)
- [Key Takeaways](#-key-takeaways)
- [Skills Demonstrated](#-skills-demonstrated)
- [Cleanup](#-cleanup)

---

## 🎥 Video Walkthrough

[![Watch the Lab 03 walkthrough on Loom](https://cdn.loom.com/sessions/thumbnails/1d9fd370634349d9abba99199e16d5c9-with-play.gif)](https://www.loom.com/share/1d9fd370634349d9abba99199e16d5c9)

▶️ **[Watch the full walkthrough on Loom](https://www.loom.com/share/1d9fd370634349d9abba99199e16d5c9)**: I build each phase live and prove the VM reads the secret with its Managed Identity.

---

## 🧭 Executive Summary

In **Lab 02** I built a two-tier app with a web VM and a database VM. In this lab I refactored it the way many real migrations go: **retire the database server, move to a managed service, and take hard-coded credentials out of the picture.**

| Build phases | Hands-on time | Azure services integrated | Passwords in app code |
|:---:|:---:|:---:|:---:|
| **6** | **~60 min** | **3** | **0** |

### Before → After

| ❌ Before · Lab 02 (IaaS) | ✅ After · Lab 03 (PaaS) |
|---|---|
| `vm-db-01`: a database on a VM | Azure SQL Database + Key Vault |
| I patch the OS and the database engine | Microsoft handles patching, backups and HA |
| I own backups, availability and disks | The password is stored once, in Key Vault |
| App credentials risk ending up in config files | The VM proves who it is with a Managed Identity |
| I size and scale the server myself | Read-only access through an RBAC role |

### What I built
- **Decommissioned** `vm-db-01` along with its OS disk and NIC, without touching the web tier.
- **Deployed Azure SQL Database** `sqldb-app` on the Basic DTU tier with locally-redundant backups.
- **Deployed Azure Key Vault** using the Azure RBAC permission model and stored the SQL admin password as the secret `SqlAdminPassword`.
- **Enabled a system-assigned Managed Identity** on `vm-web-01` and granted it **Key Vault Secrets User**, scoped to the vault only.
- **Validated with Azure Monitor** by charting DTU percentage on the new database.

> 💡 **Why it matters:** Hard-coded and leaked credentials are among the most common causes of cloud breaches. With this pattern the web server never stores a password. It gets one at runtime from a vault, using an identity Azure manages, and every read can be audited.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph SUB[Azure Subscription]
        ENTRA[Microsoft Entra ID]
        ADMIN[Cloud Admin]
        MON[Azure Monitor]
        subgraph RG2[rg-lab02-abby · from Lab 02]
            VM[vm-web-01<br/>Web VM · System-assigned MI]
            OLD[vm-db-01<br/>DECOMMISSIONED]:::removed
        end
        subgraph RG3[rg-lab03-abby · new in Lab 03]
            KV[Azure Key Vault<br/>kv-lab03-abby<br/>Secret: SqlAdminPassword]
            subgraph SRV[sql-server-abby]
                FW[Public endpoint + firewall<br/>Min TLS 1.2]
                DB[(sqldb-app<br/>Azure SQL Database)]
            end
        end
    end
    VM -- "1 · Token via managed identity" --> ENTRA
    VM -- "2 · Read secret (Key Vault Secrets User)" --> KV
    VM -- "3 · SQL login with retrieved secret" --> FW --> DB
    MON -. "4 · Observe DTU %" .-> DB
    ADMIN -. "Key Vault Administrator" .-> KV
    classDef removed fill:#fde8e8,stroke:#e05252,stroke-dasharray: 5 5,color:#a33;
```

Two resource groups in one region (East US). The web tier stays in `rg-lab02-abby`; the new PaaS data tier and secret store live in `rg-lab03-abby`.

<!-- OPTIONAL: drag lab03-topology.png onto this line in the GitHub editor to add the full-color diagram, then delete this comment -->

---

## 🔄 How a Request Flows

| # | Step | What happens |
|:-:|---|---|
| 1 | **Get an identity token** | `vm-web-01` asks Microsoft Entra ID for a token using its system-assigned Managed Identity. There is no username or password to store. |
| 2 | **Read the secret** | The token is presented to Key Vault. RBAC checks the **Key Vault Secrets User** role and returns `SqlAdminPassword` (read-only). |
| 3 | **Connect to the database** | The VM signs in to `sqldb-app` over TLS 1.2 through the server firewall, which allows Azure services. |
| 4 | **Observe** | Azure Monitor charts DTU percentage (Max) to confirm the database is live, reachable and healthy. |

---

## 🛠️ Build Walkthrough

Each phase ended with a verification check before I moved on.

### Phase 1 · Decommission the database VM
- Deleted `vm-db-01`, its OS disk and its NIC.
- Left the resource group and `vm-web-01` untouched.

> **Why delete, not stop:** a stopped VM still leaves its managed disk, NIC and IP behind. Deleting them fully retires the old tier.

### Phase 2 · Deploy Azure SQL Database
- Logical server `sql-server-abby` + database `sqldb-app`.
- Cleared the default offer and selected **DTU-based → Basic (5 DTU)**, Development workload.
- SQL authentication, LRS backups, public endpoint, minimum TLS 1.2.

> **Right-sizing:** the workload type defaults to Production (Hyperscale). Switching it to Development keeps the lab on a small tier that fits the workload.

### Phase 3 · Deploy Azure Key Vault
- `kv-lab03-abby`, Standard tier, East US.
- Permission model: **Azure RBAC** (not access policies).
- Soft-delete 90 days; purge protection off so the vault can be fully cleaned up.
- Assigned myself **Key Vault Administrator**.

> **Gotcha:** with RBAC, even the vault's creator has no data access until a role is assigned.

### Phase 4 · Store the SQL password as a secret
- Created the secret `SqlAdminPassword` (manual upload, enabled).
- Confirmed the value is hidden after storage; only metadata is shown.

> **Result:** the password lives in one audited location instead of in config files or source control.

### Phase 5 · Managed Identity + RBAC access
- Turned on a **system-assigned identity** on `vm-web-01` (Object ID issued).
- Granted **Key Vault Secrets User** to the VM identity, scoped to the vault.
- Verified in **IAM → Role assignments**.

> **Least privilege:** the VM can read secret values only. It cannot create, change or delete them.

### Phase 6 · Validate with Azure Monitor
- Opened `sqldb-app` → **Monitoring → Metrics**.
- Metric: **DTU percentage**, aggregation: **Max**.
- The chart rendered, so the database is live and observable.

> **In production:** add alerts on DTU % so I'm warned before the database becomes a bottleneck.

---

## 💻 Reproduce This Lab (Azure CLI)

The same six phases as code. Run them in **Azure Cloud Shell (Bash)**. Values in `<angle brackets>` are placeholders. Never commit real passwords to GitHub.

```bash
# ---------- Variables ----------
LOCATION="eastus"
RG_OLD="rg-lab02-abby"          # from Lab 02 (web tier)
RG="rg-lab03-abby"              # new in Lab 03
SQL_SERVER="sql-server-abby"    # must be globally unique
SQL_DB="sqldb-app"
SQL_ADMIN="<sql-admin-username>"
SQL_PASSWORD="<strong-password>" # typed once, then stored only in Key Vault
KV="kv-lab03-abby"              # must be globally unique
WEB_VM="vm-web-01"

az group create --name $RG --location $LOCATION
```

### Phase 1 · Decommission the database VM
```bash
# Look up the disk and NIC before deleting the VM
OS_DISK=$(az vm show -g $RG_OLD -n vm-db-01 --query "storageProfile.osDisk.name" -o tsv)
NIC_ID=$(az vm show -g $RG_OLD -n vm-db-01 --query "networkProfile.networkInterfaces[0].id" -o tsv)

az vm delete -g $RG_OLD -n vm-db-01 --yes
az disk delete -g $RG_OLD -n $OS_DISK --yes
az network nic delete --ids $NIC_ID
```

### Phase 2 · Deploy Azure SQL Database
```bash
az sql server create -g $RG -n $SQL_SERVER -l $LOCATION \
  --admin-user $SQL_ADMIN --admin-password "$SQL_PASSWORD" \
  --minimal-tls-version 1.2

az sql db create -g $RG -s $SQL_SERVER -n $SQL_DB \
  --edition Basic --capacity 5 --backup-storage-redundancy Local

# Firewall: allow Azure services + my admin IP
az sql server firewall-rule create -g $RG -s $SQL_SERVER -n AllowAzureServices \
  --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0
az sql server firewall-rule create -g $RG -s $SQL_SERVER -n AdminClientIP \
  --start-ip-address <your-public-ip> --end-ip-address <your-public-ip>
```

### Phase 3 · Deploy Azure Key Vault (RBAC model)
```bash
az keyvault create -n $KV -g $RG -l $LOCATION \
  --sku standard --enable-rbac-authorization true --retention-days 90

KV_ID=$(az keyvault show -n $KV --query id -o tsv)
ME=$(az ad signed-in-user show --query id -o tsv)

az role assignment create --assignee-object-id $ME --assignee-principal-type User \
  --role "Key Vault Administrator" --scope $KV_ID
# RBAC can take 1-2 minutes to apply before the next step works
```

### Phase 4 · Store the SQL password as a secret
```bash
az keyvault secret set --vault-name $KV --name SqlAdminPassword --value "$SQL_PASSWORD"
unset SQL_PASSWORD   # remove it from the shell session
```

### Phase 5 · Managed Identity + least-privilege access
```bash
az vm identity assign -g $RG_OLD -n $WEB_VM
VM_PRINCIPAL=$(az vm show -g $RG_OLD -n $WEB_VM --query identity.principalId -o tsv)

az role assignment create --assignee-object-id $VM_PRINCIPAL \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" --scope $KV_ID

az role assignment list --scope $KV_ID -o table   # verify
```

**Proof it works (run inside `vm-web-01`, Linux):** the VM gets a token from its Managed Identity and reads the secret, with no password anywhere.
```bash
TOKEN=$(curl -s -H Metadata:true \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

curl -s -H "Authorization: Bearer $TOKEN" \
  "https://kv-lab03-abby.vault.azure.net/secrets/SqlAdminPassword?api-version=7.4" \
  | python3 -c "import sys,json; print('Secret retrieved:', bool(json.load(sys.stdin).get('value')))"
```

### Phase 6 · Validate with Azure Monitor
```bash
DB_ID=$(az sql db show -g $RG -s $SQL_SERVER -n $SQL_DB --query id -o tsv)
az monitor metrics list --resource $DB_ID \
  --metric dtu_consumption_percent --aggregation Maximum --interval PT5M -o table
```

### Cleanup
```bash
az group delete -n $RG --yes --no-wait   # removes SQL server, database and Key Vault
```

---

## 🔐 Access Model

| Identity (who) | Role (what) | Scope (where) | Purpose |
|---|---|---|---|
| `vm-web-01` system-assigned MI | Key Vault Secrets User | `kv-lab03-abby` | Read secret values at runtime, nothing more |
| Cloud admin (me) | Key Vault Administrator | `kv-lab03-abby` | Create and manage secrets as the lab owner |
| Azure services | SQL firewall rule | `sql-server-abby` | Let the web VM reach the database over Azure's backbone |
| Admin client IP | SQL firewall rule | `sql-server-abby` | Direct management from my workstation |

---

## 📦 Resource Inventory

| Resource | Name | Key settings |
|---|---|---|
| Resource group | `rg-lab03-abby` | East US; holds all new Lab 03 resources |
| SQL logical server | `sql-server-abby` | Globally unique DNS name; SQL auth; public endpoint; TLS 1.2 |
| SQL database | `sqldb-app` | DTU Basic (5 DTU); LRS backups; Defender for SQL deferred |
| Key Vault | `kv-lab03-abby` | Standard; RBAC; soft-delete 90 days; public access (lab) |
| Secret | `SqlAdminPassword` | Enabled; no expiry set (lab) |
| Web VM | `vm-web-01` | From Lab 02; system-assigned Managed Identity ON |

---

## 🛡️ Lab vs. Production

How I'd harden this for a real workload:

| Lab choice | Production hardening |
|---|---|
| Key Vault open to all networks | Private endpoint or selected networks only |
| SQL authentication + stored password | **Microsoft Entra-only auth**, so the VM's identity signs in to SQL directly with no password at all |
| SQL public endpoint | Private endpoint inside the VNet; no public access |
| Purge protection off, no secret expiry | Purge protection on; expiration dates and automated rotation |
| LRS backups, Defender off | Zone- or geo-redundant backups; Defender for SQL; DTU alerts |

---

## 🧰 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Only "General Purpose – Serverless" appears in Configure database | The default offer is still applied | Remove the offer banner first, then choose DTU-based → Basic |
| "You are unauthorized to view these contents" on Secrets | RBAC vault with no data-plane role for my account | Assign myself Key Vault Administrator; wait 1–2 min |
| `vm-web-01` missing in the role-assignment picker | Identity not saved or not yet propagated | Confirm the Object ID on the Identity blade; wait about 60 s |
| SQL server creation fails | Name already taken (global DNS namespace) | Pick a more unique, lowercase server name |
| Metrics chart is empty | The new database hasn't emitted metrics yet | Wait about 5 minutes and refresh |
| Database named like the server | Auto-filled name not cleared | Databases can't be renamed. Delete it and recreate as `sqldb-app` |

---

## 🎯 Key Takeaways

- **PaaS moves the work to Azure:** patching, backups and HA become Azure's job.
- **Identities beat passwords:** a Managed Identity is like a badge attached to the resource.
- **RBAC = who + what + where.** Scope roles to the single resource that needs them.
- **Check the defaults:** confirm the workload type and tier before you click Create.
- **Verify every phase:** a metrics chart is the simplest proof that something is live.

---

## 🧠 Skills Demonstrated

`IaaS → PaaS migration` · `Azure SQL Database` · `Azure Key Vault` · `Secrets management` · `Managed Identities` · `Azure RBAC` · `Least privilege` · `Microsoft Entra ID` · `Firewall rules` · `Azure Monitor` · `Right-sizing resources` · `Resource cleanup`

---

## 🧹 Cleanup

Deleting `rg-lab03-abby` removes the SQL server, database and Key Vault in one step. Purge protection was left off so the vault could be fully removed. `rg-lab02-abby` stays in place for Lab 04.

---

## ⏭️ Up Next

**LAB 04: Infrastructure as Code with Terraform**

---

<p align="center">
  <b>Abby Shawkat</b> · Building toward cloud engineering, one hands-on Azure lab at a time.<br/>
  📄 Full write-up: <a href="Lab03-Modernizing-PaaS-Securing-Secrets-Abby-Shawkat.pdf">Lab 03 PDF</a>
</p>
