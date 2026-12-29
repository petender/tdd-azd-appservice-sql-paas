# App Service SQL PaaS — Finance Portfolio Demo

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com)

A fully **PaaS** demo environment for a finance web application running on **Azure App Service** with **Azure SQL Database** as the backend. Demonstrates portfolio management and transaction tracking for mid-market financial services, orchestrated through Azure Developer CLI (`azd`).

## Architecture

```
User → App Service (.NET) → Azure SQL Database
                ↓
         Key Vault (vaulted configuration)
         Application Insights (telemetry)
```

## Azure Services

| Service | Purpose |
|---------|---------|
| Azure App Service (Linux) | Web application hosting |
| Azure SQL Database | Financial data persistence |
| Azure Key Vault | Secrets and connection string management |
| Application Insights | APM and telemetry |

> [!NOTE]
> This repository provisions the PaaS infrastructure. It does not contain an application source package for `azd deploy`; deploy application code separately or add a `services` entry to `azure.yaml`.

## Quickstart

Install Azure CLI and the .NET 10 SDK as well as `azd`. Sign in to both CLIs
using the same Microsoft Entra user and subscription. The user must be able to
configure the SQL server and read the App Service managed identity in Entra ID.
The deployment machine must be able to reach Azure SQL on port 1433.

```bash
git clone https://github.com/petender/tdd-azd-appservice-sql-paas.git
cd tdd-azd-appservice-sql-paas
azd init
azd env set AZURE_SQL_ADMIN_IP YOUR_PUBLIC_IPV4
azd up
```

Replace `YOUR_PUBLIC_IPV4` with the public IPv4 address seen by Azure SQL, not a private LAN address. The
post-provision hook temporarily allows that address, creates the App Service's
database user and roles, and removes the temporary rule. Rerun `azd provision`
after the App Service outbound IPs change. Existing SQL access may be disrupted
while the original broad Azure-services firewall rule is removed.
Enabling Key Vault purge protection is irreversible and can delay reuse of a
vault name after deleting the environment.

## Security

- Managed Identity for service-to-service authentication
- TLS 1.2 enforced on all endpoints
- Azure SQL firewall rules restricted to App Service outbound IPs (no broad Azure-service rule)
- Key Vault deployment for secret storage; SQL uses passwordless managed identity
