# Architecture

Jetstream is part of the Cirrus ecosystem and responsible for running automated experiment analyses.

![Cirrus overview](https://github.com/mozilla/jetstream/blob/main/docs/cirrus.png)
*High-level overview of Cirrus*

Jetstream is [scheduled to run in Airflow](https://github.com/mozilla/telemetry-airflow/blob/e5de501d8063cc366e9bb546135f3866136cb47d/dags/jetstream.py#L22) daily. The daily runs will analyze all experiments that are currently active or just ended the day before and write metrics, statistics and errors for each experiment to BigQuery. Active V1 experiments and V4 experiments (Nimbus experiments) are retrieved from the [Experimenter API](https://experimenter.services.mozilla.com/api/v1/experiments/). Features for Nimbus experiments are evaluated by fetching their definitions from the [nimbus-shared repository](https://github.com/mozilla/nimbus-shared/blob/fdb57e96fe7a62d3cdf4666af3e7cdbfccd329fd/types/features.ts#L1).

Jetstream also fetches custom experiment confis from [jetstream-config](https://github.com/mozilla/jetstream-config) for analysis. When a new custom config gets merged into jetstream-config, the CI will trigger Jetstream to re-run all analyses for the experiment affected by the config. CircleCI will report on the status of the analysis run and link to the Cloud Logging logs.

After writing analyses results to BigQuery, statistics data is exported to the `mozanalysis` bucket in GCS as JSON. The JSON data is accessed by the analysis dashboard to display results. 

## BigQuery Artifacts

Analysis data is written to the `mozanalysis` dataset in the `moz-fx-data-experiments` GCP project. For each experiment and analysis period, calculated metrics and statistics are written to separate tables named after the experiment slug and the analysis period. Additionally, for each experiment and analysis period, statistic views are generated.

All of the tables created via Jetstream are subject to [Shredder](https://github.com/mozilla/bigquery-etl/blob/c48bef314c522c91b65289c0e80c35e357700605/bigquery_etl/shredder/delete.py#L404).

For more information about the table artifacts see [Jetstream on DTMO](https://docs.telemetry.mozilla.org/datasets/jetstream.html).

## Error Handling

Jetstream logs errors to the console and, optionally, to the `monitoring.logs` BigQuery table. Logging to BigQuery is enabled by default when running Jetstream via Airflow, as it allows for better alerting and monitoring of errors. It is by default disabled for runs triggered via the jetstream-config CI.

Errors can also be viewed on the [Jetstream error dashboard](https://sql.telemetry.mozilla.org/dashboard/jetstream-errors?p_experiment=%25) in Redash.