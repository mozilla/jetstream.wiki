Statistics reduce observations of many clients to a set of rows describing the population.

Statistics are defined in code at https://github.com/mozilla/jetstream/blob/main/jetstream/statistics.py.

A Summary represents a combination of a statistic and a metric.

Statistics that Jetstream knows about include:

* `binomial`: Binomial outcome with bootstrapped CIs for differences between branches
* `bootstrap_mean`: Mean with bootstrapped confidence intervals
* `count`: A count of rows
* `deciles`: Bootstrapped confidence intervals for differences between branches at deciles