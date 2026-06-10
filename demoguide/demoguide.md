# Demo Guide - appservice-sql-paas

📑 Demo Guide Contents

---

### appservice-sql-paas - demo scenario

<div style="background: lightgreen;
            font-size: 14px;
            color: black;
            padding: 5px;
            border: 1px solid lightgray;
            margin: 5px;">

**Note:** Below demo steps should be used **as a guideline** for doing your own demos.

</div>

---

### 1. What Resources are getting deployed

This scenario deploys a finance PaaS stack on App Service, Azure SQL Database, and Key Vault.
It demonstrates secure secret handling and operational visibility without VMs.

- rg-sqlpaasdmo - Azure Resource Group.
- app-appservice-sql-paas-sqlpaasdmo-e2ln - App Service.
- asp-appservice-sql-paas-sqlpaasdmo - App Service Plan.
- sql-appservice-sql-paas-sqlpaasdmo-e2ln and sqldb-appservice-sql-paas-sqlpaasdmo - SQL resources.
- kv-sqlpaas-sql-e2lnjh - Key Vault.
- log-appservice-sql-paas-sqlpaasdmo and appi-appservice-sql-paas-sqlpaasdmo - monitoring.

<img src="images/resource-group-overview.png" alt="Resource group overview in Azure Portal" style="width:70%;" />
<br></br>

<img src="images/deployment-history.png" alt="Deployment history in Azure Portal" style="width:70%;" />
<br></br>

<img src="images/appservice-configuration.png" alt="App Service configuration blade" style="width:70%;" />
<br></br>

<img src="images/sql-overview.png" alt="Azure SQL database overview" style="width:70%;" />
<br></br>

### 2. What can I demo from this scenario after deployment

Pre-demo checklist:

- PASS: `az group show --name rg-sqlpaasdmo --output table`
- PASS: `az webapp show --name app-appservice-sql-paas-sqlpaasdmo-e2ln --resource-group rg-sqlpaasdmo --query state -o tsv`
- PASS: `az sql db show --name sqldb-appservice-sql-paas-sqlpaasdmo --server sql-appservice-sql-paas-sqlpaasdmo-e2ln --resource-group rg-sqlpaasdmo --query status -o tsv`

Demo flow (Technical, 30 minutes):

1. (4 min) Open Resource Group and explain the full PaaS topology.
2. (5 min) Open App Service configuration and show secure app settings pattern.
3. (5 min) Open Key Vault secrets list and explain secret reference flow.
4. (5 min) Open SQL Database overview and discuss sizing and connectivity.
5. (6 min) Open live app URL and perform a small finance CRUD walkthrough.
6. (5 min) Open Application Insights and show requests/dependencies.

Live URL:

- https://app-appservice-sql-paas-sqlpaasdmo-e2ln.azurewebsites.net

Contingency playbook:

- App down:
  - Diagnose: `az webapp show -n app-appservice-sql-paas-sqlpaasdmo-e2ln -g rg-sqlpaasdmo --query state -o tsv`
  - Recover: `az webapp restart -n app-appservice-sql-paas-sqlpaasdmo-e2ln -g rg-sqlpaasdmo`
- SQL connectivity issue:
  - Diagnose: check Key Vault reference and SQL firewall.
  - Recover: refresh app settings and restart app service.
- Key Vault access denied:
  - Diagnose: managed identity role assignment at vault scope.
  - Recover: reapply Key Vault role assignment and retry.

<img src="images/homepage.png" alt="Deployed web app homepage" style="width:70%;" />
<br></br>

---


