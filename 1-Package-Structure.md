* 1 core function for each metric or calculation type: [calcPercChangeSimple()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_calcPercChangeSimple.R), [calcPercChangeMCMC()](https://github.com/SOLV-Code/MetricsCOSEWIC/blob/main/R/Module_calcPercChangeMCMC.R)

* Variations are handled as options within each function: calcPercChangeMCMC()  currently has a JAGS and pre-compiled STAN version, others could be added

* Core functions are rolled up into various wrappers: comparePercChange() calculates 3 versions of the metric (deterministic, JAGS MCMC, and STAN MCMC) and generates summary plots comparing the three.

* The wrapper functions are rolled up into a main functions: multiFit() takes a data set, applies the comparePercChange() function to each one and generates summary output.
