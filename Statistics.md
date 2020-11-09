Statistics reduce observations of many clients to a set of rows describing the population.

Statistics are defined in code at https://github.com/mozilla/jetstream/blob/main/jetstream/statistics.py.

A Summary represents a combination of a statistic and a metric.

You can also specify _pre-treatments_, which perform some filtering or processing function upstream of the statistics.

Supported pretreatments are listed below. Some pretreatments accept parameters, which are listed below the name of the pretreatment.

* `remove_nulls`: Remove rows with null values
* `remove_indefinites`: Remove rows with null or infinite values
* `censor_highest_values`: Removes the highest _fraction_ of rows.
  * `fraction`: Fraction of rows to remove. Defaults to 1 - 1e-5.
* `log`: Log-transforms the metric column.
  * `base`: Base of the logarithm. Defaults to 10.0.
* `zero_fill`: Replace null values with zero.

**Statistics** that Jetstream knows about are listed below. Some statistics accept parameters, which are listed below the name of the statistic.

* `binomial`: Binomial outcome with bootstrapped CIs for differences between branches
* `bootstrap_mean`: Mean with bootstrapped confidence intervals. Removes the top 0.001% of values by default.
  * `num_samples`: Number of bootstrap samples to compute. Defaults to 10,000.
  * `drop_highest`: Fraction of highest samples to drop. Defaults to 1e-4.
* `count`: A count of rows
* `deciles`: Bootstrapped confidence intervals for differences between branches at deciles
  * `num_samples`: Number of bootstrap samples to compute. Defaults to 10,000.
* `empirical_cdf`: A sampled eCDF of each branch's distribution for a metric. Parameters are:
  * `log_space`: Whether the CDF should be sampled at geometric (instead of linear) intervals (default: false)
  * `grid_size`: Number of samples (default: 256)
* `kernel_density_estimate`: A sampled KDE of each branch's distribution for a metric. Parameters are:
  * `bandwidth`, `adjust`, `kernel`: see https://www.statsmodels.org/stable/generated/statsmodels.nonparametric.kde.KDEUnivariate.fit.html
  * `gridsize`: Number of samples (default: 256)
  * `log_space`: Whether the KDE should be sampled at geometric (instead of linear) intervals (default: false)