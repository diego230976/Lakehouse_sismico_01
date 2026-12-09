# Lakehouse_sismico_01
Pipeline medalhão de terremotos no Databricks

## Databricks Asset Bundles

Estrutura: `databricks.yml` (bundle e targets `dev`/`prod`) e `resources/sismos_job_yaml.yml` (job bronze → silver → gold, em compute serverless).

```powershell
databricks auth login --host https://dbc-1261314e-57ea.cloud.databricks.com
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run sismos_job_yaml -t dev --params fonte=emsc,ano=2025
```
