# Experiment Analysis

When analyzing experiments, the following steps are executed for each experiment:

<img src="https://github.com/mozilla/jetstream/blob/main/docs/analysis-steps.png?v=4&s=200" width="300" >

A [default configuration](https://github.com/mozilla/jetstream/tree/main/jetstream/config) which depends on the experiment type and, if defined, a custom configuration provided via the [jetstream-config](https://github.com/mozilla/jetstream-config) repository are parsed and used for analysis. The experiment definition and config parameters are used to run some checks to determine if the experiment can be analyzed. These checks include, for example, validating start dates, end dates and enrollment periods.

If the experiment is valid, then metrics are calculated for each analysis period (daily, weekly, overall) and written to BigQuery. Next, for each segment, first pre-treatments are applied to the metrics data which is then used to calculate statistics. Statistics data is written to BigQuery and later exported to GCS as JSON. 
