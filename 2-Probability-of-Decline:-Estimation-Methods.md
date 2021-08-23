## Data Prep

* Need to scale the data to work with default priors
* Smoothing and log-transform options
* Missing data: currently requires at least half the years in a time window (discussions)
* True zeroes:  user-specified replacement infilling approach form [Perry et al. (2021)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0245941).

## Calculation Steps

* 3 options to calculate slope for linear trend lines
* Simple deterministic regression, built around .lm.fit()
* MCMC built around jags() form the [rjags package](https://cran.r-project.org/web/packages/rjags/rjags.pdf)  with a [built-in model file](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_Trend_JAGS.R), or the option for using a custom model file
* MCMC built around precompiled STAN implementation using [stan_lm()](https://mc-stan.org/rstanarm/reference/stan_lm.html) from the [rstanarm package](https://mc-stan.org/rstanarm/index.html).
* Calculate Percent Change from slope
* Calculate Probability of Decline from posterior distribution of Percent Change

## More Info

* [Progress report](https://drive.google.com/drive/folders/1y1d0TF8v2kWWbHXkTaK0mb3BQjUc7xrZ?usp=sharing )



