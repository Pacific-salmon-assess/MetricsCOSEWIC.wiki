## Data Prep

Need to scale the data to work with default priors
Smoothing and log-transform options
Missing data: currently requires at least half the years in a time window (discussions)
True zeroes:  user-specified replacement OR Perry et al. (2021) approach

## Calculation Steps

3 options to calculate slope for linear trend lines
Simple deterministic regression, built around .lm.fit()
MCMC built around jags()  with a built-in model file (slide at the end), or the option for using a custom model file
MCMC built around precompiled STAN implementation using stan_lm() from the rstanarm package 
Calculate Percent Change from slope
Calculate Probability of Decline from posterior distribution of Percent Change

## More Info

Progress report at https://drive.google.com/drive/folders/1y1d0TF8v2kWWbHXkTaK0mb3BQjUc7xrZ?usp=sharing 



