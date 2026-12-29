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

```bash
git clone https://github.com/petender/tdd-azd-appservice-sql-paas.git
cd tdd-azd-appservice-sql-paas
azd init
azd up
```

## Security

- Managed Identity for service-to-service authentication
- TLS 1.2 enforced on all endpoints
- Azure SQL firewall rules restricted to App Service outbound IPs (no broad Azure-service rule)
- Key Vault deployment for secret storage; SQL uses passwordless managed identity
