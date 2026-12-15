# NHS Lakehouse on Azure

End-to-end Azure data engineering project using public NHS England A&E data.

**Pipeline:** Azure Data Factory → ADLS Gen2 → Azure Databricks (Bronze / Silver / Gold, Delta Lake) → Power BI

## Status
🚧 In progress (Dec 2026 – Jan 2027)

## Architecture
- **Storage:** ADLS Gen2 (hierarchical namespace), containers `bronze`, `silver`, `gold`
- **Region:** Switzerland North (Azure for Students region policy restricts allowed regions)
- **Redundancy:** LRS (cost-optimised for a learning project)
- **Cost control:** monthly budget with alerts at 50% and 90%

## Data
NHS England monthly A&E Attendances and Emergency Admissions (CSV), Dec 2025 – Oct 2026.

## Progress log
- **15 Dec 2026:** Azure for Students set up, budget alert, resource group, ADLS Gen2 storage account with bronze/silver/gold containers, first A&E file loaded to bronze, repo created.
- Key Vault (RBAC permission model), first secret, Key Vault Secrets Officer and Storage Blob Data Contributor roles, switched storage access from access key to Microsoft Entra ID.
