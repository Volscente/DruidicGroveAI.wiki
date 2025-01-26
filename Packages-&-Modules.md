# Packages
## bigquery_connector
It includes modules for creating a BigQuery connector in order to interact with BigQuery
>[!NOTE]
>Remember to check the `README.md` in order to understand how to login in `gcloud`

>[!WARNING]
>PyTest are skipped. GCP credentials are not stored in GitHub Secrets.

## data_preparation
It includes classes and functions for preparing data to the training phase.

>[!NOTE]
>Class `StackOverflowDataPreparation` implements a Data Preparation object for the Stack Overflow Answer Score Classification use case.

## general_utils
It includes modules for performing general operations (not related to any particular SDK)

## logging_module
It includes modules for instancing and retrieving logging utilities