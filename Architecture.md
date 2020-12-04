# Architecture

Jetstream is part of the Cirrus ecosystem and responsible for running automated experiment analyses.

![Cirrus overview](https://github.com/mozilla/jetstream/blob/main/docs/cirrus.png)
*High-level overview of Cirrus*

Jetstream is [scheduled to run in Airflow](https://github.com/mozilla/telemetry-airflow/blob/e5de501d8063cc366e9bb546135f3866136cb47d/dags/jetstream.py#L22) daily. The daily runs will analyze all experiments that are currently active or just ended the day before and write metrics, statistics and errors for each experiment to BigQuery. Active V1 experiments and V6 experiments (Nimbus experiments) as well as probe sets are retrieved from the [Experimenter API](https://experimenter.services.mozilla.com/api/v1/experiments/).

Jetstream also fetches custom experiment configs from [jetstream-config](https://github.com/mozilla/jetstream-config) for analysis. When a new custom config gets merged into jetstream-config, the CI will trigger Jetstream to re-run all analyses for the experiment affected by the config. CircleCI will report on the status of the analysis run and link to the Cloud Logging logs.

After writing analyses results to BigQuery, statistics data is exported to the `mozanalysis` bucket in GCS as JSON. The JSON data is accessed by the analysis dashboard to display results. 

## BigQuery Artifacts

Analysis data is written to the `mozanalysis` dataset in the `moz-fx-data-experiments` GCP project. For each experiment and analysis period, calculated metrics and statistics are written to separate tables named after the experiment slug and the analysis period. Additionally, for each experiment and analysis period, statistic views are generated.

All of the tables created via Jetstream are subject to [Shredder](https://github.com/mozilla/bigquery-etl/blob/c48bef314c522c91b65289c0e80c35e357700605/bigquery_etl/shredder/delete.py#L404).

For more information about the table artifacts see [Jetstream on DTMO](https://docs.telemetry.mozilla.org/datasets/jetstream.html).

## Error Handling

Jetstream logs errors to the console and, optionally, to the `monitoring.logs` BigQuery table. Logging to BigQuery is enabled by default when running Jetstream via Airflow, as it allows for better alerting and monitoring of errors. It is by default disabled for runs triggered via the jetstream-config CI.

Errors can also be viewed on the [Jetstream error dashboard](https://sql.telemetry.mozilla.org/dashboard/jetstream-errors?p_experiment=%25) in Redash.

# Scaling Jetstream

To ensure analysis results are available in a timely manner, Jetstream implements two approaches for reducing the time required to run experiment analyses:
* Parallelization of experiment analyses using [Argo](https://argoproj.github.io/)
* Parallelizaiton of lower-level calculations (statistics, segments, ...) using [Dask](https://dask.org/)

### Parallelizing experiment analyses

[Argo](https://argoproj.github.io/) is a light-weight workflow engine for orchestrating parallel jobs on Kubernetes and is capable of creating tasks dynamically that will be executed in parallel. Using Argo, the analyses for different experiments and analysis dates are split into separate jobs that run in parallel on the `jetstream` Kubernetes cluster in the `moz-fx-data-experiment-analysis` GCP project.

Argo expects each step in the workflow to be a container. The existing Jetstream container can be used for each of these steps. In each step of the workflow, Jetstream's entrypoint script is invoked with parameters specifying the Jetstream command that should be executed. These commands are:
* `run --date=<analysis_date> --experiment_slug=<experiment to be analysed>`: run analysis for a specific date for a specific experiment
* `export-statistics-to-json --experiment_slug=<experiment to be analysed>`: export all available analysis data for a specific experiment to GCS

The full workflow definition is defined in [the `workflows/run.yaml` file](https://github.com/mozilla/jetstream/blob/main/jetstream/workflows/run.yaml).

Depending on how Jetstream is invoked (`rerun`, `run-argo`, or `rerun_config_changed`), Jetstream will determine the dates and experiments that are to be analyzed and injects them as parameters into `run.yaml` before launching the workflow. Argo will create separate jobs for each experiment and each analysis date. Once the analysis is complete, data gets exported as JSON to GCS.

#### Setup

Currently, the `jetstream` Kubernetes cluster is set up following [Argo's installation guide](https://github.com/argoproj/argo/blob/master/docs/quick-start.md):
* When creating the cluster, Bigquery and Compute Engine read/write permissions need to be enabled
* Installing Argo:
	* Create an `argo` namespace: `kubectl create ns argo`
	* Install commonly used components: `kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/stable/manifests/quick-start-postgres.yaml`
	* Create new `clusterrole`: `kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=argo:default --namespace=argo`
* The [`jetstream` DAG in Airflow](https://github.com/mozilla/telemetry-airflow/blob/master/dags/jetstream.py) triggers the `run-argo` job daily and either requires Compute Engine API access or the parameters `cluster_ip` and `cluster_cert` need to be provided
	* Currently the Airflow cluster does not have Compute Engine API access, so the cluster IP and certificate are store as secrets and used for running Jetstream


#### Argo Dashboard

For debugging or viewing Argo workflows, to connect to Argo dashboard forward port by running:

```
gcloud container clusters get-credentials jetstream --zone us-central1-a --project moz-fx-data-experiments && kubectl port-forward --namespace argo $(kubectl get pod --namespace argo --selector='app=argo-server' --output jsonpath='{.items[0].metadata.name}') 8080:2746
```

The dashboard can than be accessed via [127.0.0.1:8080](http://127.0.0.1:8080) through the web browser.


### Parallelizing lower-level calculations

In addition to running experiment analyses in parallel, [Dask](https://dask.org/) is used to parallelize lower-level calculations. The following steps could be executed in parallel:
* Analyses for each analysis period (daily, weekly, overall)
* Analyses for different segments
* Calculating statistics defined for an experiment analysis

The [`dask.delayed interface`](https://docs.dask.org/en/latest/delayed.html) is used to turn the functions executing these steps into tasks that are added to a task graph which executes these steps in parallel. Dask is configured to use as many cores as are available on the machine by default, with 1 worker for each core. [Multi-threading being avoided, instead processes are used](https://docs.dask.org/en/latest/scheduling.html#local-threads) since the code is dominated by Python code, otherwise there wouldn't be any speedup due Python's Global Interpreter Lock. To manually restrict the number of processes, the `JETSTREAM_PROCESSES` environment variable can be used.
