# App Service SQL PaaS — Finance Portfolio Demo

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com)

A fully **PaaS** demo environment for a finance web application running on **Azure App Service** with **Azure SQL Database** as the backend. Demonstrates portfolio management and transaction tracking for mid-market financial services, orchestrated through Azure Developer CLI (`azd`).

## Architecture

```
User → App Service (.NET) → Azure SQL Database
                ↓
         Key Vault (secrets)
         Application Insights (telemetry)
```

## Azure Services

| Service | Purpose |
|---------|---------|
| Azure App Service (Linux) | Web application hosting |
| Azure SQL Database | Financial data persistence |
| Azure Key Vault | Secrets and connection string management |
| Application Insights | APM and telemetry |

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
- Azure SQL firewall rules restricted to App Service outbound IPs
- Key Vault for secret management (no secrets in code)
