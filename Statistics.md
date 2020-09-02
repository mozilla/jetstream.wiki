Statistics reduce observations of many clients to a set of rows describing the population.

Statistics are defined in code at https://github.com/mozilla/jetstream/blob/main/jetstream/statistics.py.

A Summary represents a combination of a statistic and a metric.

Statistics that Jetstream knows about include:

* `binomial`: Binomial outcome with bootstrapped CIs for differences between branches
* `bootstrap_mean`: Mean with bootstrapped confidence intervals
* `count`: A count of rows
* `deciles`: Bootstrapped confidence intervals for differences between branches at deciles
* `empirical_cdf`: A sampled eCDF of each branch's distribution for a metric. Parameters are:
  * `log_space`: Whether the CDF should be sampled at geometric intervals (default: false)
  * `grid_size`: Number of samples (default: 256)
* `kernel_density_estimate`: A sampled KDE of each branch's distribution for a metric. Parameters are:
  * `bandwidth`, `adjust`, `kernel`: see https://www.statsmodels.org/stable/generated/statsmodels.nonparametric.kde.KDEUnivariate.fit.html
  * `gridsize`: Number of samples (default: 256; will be rounded up to a power of 2)