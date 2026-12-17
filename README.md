# Azure Data Engineering Project: Tokyo Olympics pipeline with Data Factory, Databricks, ADLS Gen2 and Synapse

**An end-to-end Azure data engineering pipeline on the Tokyo 2020 Olympics dataset: Azure Data Factory copies five CSVs from GitHub into Azure Data Lake Storage Gen2, Azure Databricks (PySpark) cleans and analyses them, and Azure Synapse Analytics queries the transformed data.**

![Architecture](architecture.png)

---

## What this project does

- **Ingest (ADF):** a parameterised pipeline reads [`config/git_config_olympics.json`](config/git_config_olympics.json), a list of `{relative URL, file name}` pairs, and uses a ForEach + Copy activity to pull `Athletes`, `Coaches`, `EntriesGender`, `Medals` and `Teams` from this repo's raw GitHub URLs into the `raw-data` folder of the ADLS Gen2 container.
- **Transform (Databricks):** [`Databricks/Tokyo_Olympic_Transformation.ipynb`](Databricks/Tokyo_Olympic_Transformation.ipynb) mounts the container with a service principal (OAuth), reads the CSVs with schema inference, casts `EntriesGender` counts to integers, finds the top 10 gold-medal countries and the male/female entry share per discipline, and writes each table to `transformed-data/` as a single CSV.
- **Analyse (Synapse):** [`Synapse/Synapse data analysis.sql`](Synapse/Synapse%20data%20analysis.sql) has queries for athletes per country, medals per country, and average entries by gender per discipline.

## Architecture

```mermaid
flowchart TB
    GH["GitHub raw CSVs<br/>Datasets/*.csv"] -->|"ADF: Lookup config → ForEach → Copy (HTTP)"| RAW[("ADLS Gen2<br/>tokyo-olympic-data/raw-data")]
    RAW -->|"mount (service principal)"| DBX["Azure Databricks<br/>PySpark notebook"]
    DBX --> TR[("ADLS Gen2<br/>transformed-data/")]
    TR --> SYN["Azure Synapse Analytics<br/>SQL queries"]
    SYN --> BI["Dashboards / reports"]
```

## Prerequisites

- An Azure subscription (the free account works) and permission to create resources.
- A storage account with hierarchical namespace (ADLS Gen2) and a container, for example `tokyo-olympic-data`.
- Azure Data Factory, an Azure Databricks workspace (a small single-node cluster is enough) and an Azure Synapse workspace.
- A Microsoft Entra ID app registration (service principal) with **Storage Blob Data Contributor** on the storage account.

## Setup and run order

```bash
git clone https://github.com/deept-agl/Olympics_AzureDE_pipeline.git
```

| # | Where | Step | What happens |
|---|---|---|---|
| 1 | Azure portal | Create the storage account (HNS on), container `tokyo-olympic-data` with folders `raw-data/` and `transformed-data/`. | Your data lake. |
| 2 | ADF | Create an HTTP linked service with base URL `https://raw.githubusercontent.com/` and an ADLS Gen2 linked service. Build a pipeline: Lookup on `config/git_config_olympics.json`, then ForEach over it with a Copy activity using `p_relativeurl` as the source path and `p_file_name` as the sink file name. Point the URLs at your fork if you fork this repo. | Five CSVs land in `raw-data/`. |
| 3 | Entra ID | Register an app, create a client secret, and give it Storage Blob Data Contributor. | Lets Databricks read and write the lake. |
| 4 | Databricks | Import the notebook. In the `configs` cell fill in `client.id`, `client.secret` (better: read it from a Databricks secret scope with `dbutils.secrets.get`) and your tenant ID in the endpoint. Change `abfss://tokyo-olympic-data@olympicsdataazure...` to your storage account. Run all cells. | Mounts `/mnt/tokyoolympic`, transforms the data and writes `transformed-data/`. |
| 5 | Synapse | Create a lake database or external tables over `transformed-data/` (Athletes, Coaches, EntriesGender, Medals, Teams), then run `Synapse/Synapse data analysis.sql`. | Analytics queries. |

**Secrets:** never commit the client secret. The notebook in the repo has it blank on purpose.

## Expected output

- `raw-data/` has 5 CSVs. `transformed-data/` has one folder per table with a single CSV part file.
- In Databricks, the top 10 gold-medal countries (USA, China and Japan at the top for Tokyo 2020) and the female/male share for each discipline.
- In Synapse, athletes per country, total gold/silver/bronze per country, and average male and female entries per discipline.

## Troubleshooting

| Problem | Fix |
|---|---|
| `AuthorizationPermissionMismatch` on mount | The service principal needs Storage Blob Data Contributor on the storage account. Role assignments can take a few minutes. |
| `Directory already mounted` | Run `dbutils.fs.unmount("/mnt/tokyoolympic")` and mount again. |
| ADF copy fails with 404 | Check `p_relativeurl`: it must be `owner/repo/refs/heads/<branch>/Datasets/<file>.csv`. This repo's branch is `master`. |
| Synapse can't read the files | Grant the Synapse workspace identity access to the storage account. |

## Cleanup

Delete the resource group (storage account, Data Factory, Databricks and Synapse), and delete the app registration in Entra ID. Stop the Databricks cluster first if you want to keep the workspace.

## What you'll learn

- Metadata-driven ingestion in Azure Data Factory (Lookup + ForEach + Copy)
- Mounting ADLS Gen2 in Databricks with a service principal
- PySpark transformations and writing back to the lake
- Querying lake data from Azure Synapse
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
