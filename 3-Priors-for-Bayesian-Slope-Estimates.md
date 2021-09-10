**JUST A PLACEHOLDER WITH SOME NOTES**


# Challenge

working, but need to sort out robust setting of priors (especially tau values for slope and intercept) so that the function handles different magnitudes of input values (e.g. raw values for different stocks, log-smoothed values)

# Current Approach

* found this handy ref on converting distr. specifications: [Translating Probability DensityFunctions: From R to BUGS and BackAgain](https://journal.r-project.org/archive/2013-1/lebauer-dietze-bolker.pdf)
* based on that: tau = (1/sigma)^2 and sigma = 1/sqrt(tau)
 
-> Need to find a rule of thumb that adjusts the tau based on order of magnitude in the input data

# Conversion Table

| tau |	sigma |
| -- | -- |
1  | 1
0.1 	  | 3.16
0.001 	  | 31.62
0.0001 	  | 100.00
0.00001 	  | 316.23
0.0000001 	  | 3,162.28
0.000000001 	  | 31,622.78
0.000000000010 	  | 316,227.77
0.000000000001 	  | 1,000,000.00

# Proposed Rule

(testing still to be done, starting with the def'n below)

## intercept priors

* intercept~ dnorm(p_intercept, tau_intercept)
* p_intercept = median(input data)
* tau_intercept = (1/ max(input data))^2

## slope priors

* slope ~ dnorm(p_slope, tau_slope)
* p_slope = 0
* tau_slope = similar to Holt&Ogden code, but modified a bit
   * specify a range of perc changes as -200 (extinct in 1.5 gen) to 1000 (10* increase in 3 gen)
   * convert that to slopes for the observed data (e.g. if max(obs) is 1000, then -200% over 12 years = -2000 over 11 time steps is a slope of -181.8 and +1000% is a slope of +909. (Holt&Ogden has a convert.decline() fn to do this)
   * set sigma at 1/2 the slope for the 10fold increase, so that the 10fold increase is capture in the +- 2SD range of the prior distr. (i.e. 454 in the example above)
   * convert sigma to tau as above (i.e. 454 -> 0.000004851637)
