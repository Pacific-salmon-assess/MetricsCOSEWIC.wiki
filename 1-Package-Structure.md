* 1 core function for each metric or calculation type: [calcPercChangeSimple()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_calcPercChangeSimple.R), [calcPercChangeMCMC()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_calcPercChangeMCMC.R)

* Variations are handled as options within each function: [calcPercChangeMCMC()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_calcPercChangeMCMC.R)  currently has a JAGS and pre-compiled STAN version, others could be added

* Core functions are rolled up into various wrappers: [comparePercChange()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_comparePercChange.R) calculates 3 versions of the metric (deterministic, JAGS MCMC, and STAN MCMC) and generates summary plots comparing the three.

* The wrapper functions are rolled up into a main functions: [multiFit()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_multiFit.R) takes a data set, applies the [comparePercChange()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_comparePercChange.R) function to each *Designatable Unit*, and generates summary output.
