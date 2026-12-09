# Lakehouse_sismico_01
Pipeline medalhão de terremotos no Databricks

## Databricks Asset Bundles

Estrutura: `databricks.yml` (bundle e targets `dev`/`prod`) e `resources/sismos_job_yaml.yml` (job `pipeline_terremotos`: bronze → silver → gold, notebooks na raiz do repositório).

### Pré-requisitos
- [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install) v0.218 ou superior.
- Um workspace Databricks com compute serverless.

### Uso
```powershell
# autenticação (OAuth, abre o navegador; nada de token no repositório)
databricks auth login --host https://<seu-workspace>.cloud.databricks.com

databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run pipeline_terremotos -t dev
```

Defina o `host` do seu workspace no target de `databricks.yml` ou use um perfil local (`~/.databrickscfg`) / a variável `DATABRICKS_HOST`.

## Segurança
- **Nunca** versione tokens (PAT), segredos, `.env` ou `~/.databrickscfg`. Use `databricks auth login` (OAuth).
- Credenciais usadas nos notebooks devem vir de Databricks Secrets (`dbutils.secrets.get`), nunca do código.
- A pasta `.databricks/` (estado local do deploy) é ignorada pelo Git.
