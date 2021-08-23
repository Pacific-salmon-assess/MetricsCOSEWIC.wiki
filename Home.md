### Status assessment Context

The [Species at Risk Act](https://laws.justice.gc.ca/eng/acts/S-15.3/) established the principles for identifying species at risk in Canada. The *Committee on the Status of Endangered Wildlife* ([COSEWIC](https://cosewic.ca/index.php/en-ca/)) was established to implement these principles. COSEWIC developed a set of metrics and guidelines, building on the criteria and applications established by the *International Union for Conservation of Nature* ([IUCN](https://www.iucn.org/)). 

DFO's *Wild Salmon Policy* ([WSP](https://www.pac.dfo-mpo.gc.ca/fm-gp/salmon-saumon/wsp-pss/index-eng.html)) established the principles for assessing the status of Pacific salmon. [Holt et al. (2009)](https://www.dfo-mpo.gc.ca/csas-sccs/publications/resdocs-docrech/2009/2009_058-eng.htm) developed a set of standard metrics for implementing WSP status assessments, adapting the status considerations used by COSEWIC and IUCN to the characteristics of wild Pacific salmon (i.e. variability in abundance, age structure, semelparity). 


### Package Purpose

Status assessments by the COSEWIC use a standard set of metrics to improve consistency and transparency of status designations. However, implementation details of the metric calculations can vary, as custom code is developed by the analysts for each assessment. In addition, the types of data that are available can differ widely between species groups (e.g. birds vs. marine fish), making case-specific adaptations necessary (e.g. data transformations). We have initiated the development of an R package designed to standardize and streamline the calculation of key status metrics: percent change and probability of decline.

Our package development built on previous code implementations of [WSP status metrics](https://github.com/Pacific-salmon-assess/WSP-Metrics-Pkg).

[Holt and Ogden (2013)](https://waves-vagues.dfo-mpo.gc.ca/Library/351191.pdf) developed a software program for automating the WSP metric calculations. This software package was built in the R statistical computing language using the PBSModelling package ([Schnute et al. (2019) ](https://cran.r-project.org/web/packages/PBSmodelling/PBSmodelling.pdf))for the graphical user interface (front-end for Tcl/Tk) and used the Metropolis MCMC algorithm for Bayesian estimates of the Probability of Decline (PoD) Metric.

The *WSPMetrics* package adapted the WSP metrics code from Holt and Ogden (2013) into a stand-alone package, and implemented 2 major changes:

* include wrapper functions that process a batch of data sets with a single function call and produce compact output summaries 
* migrate Bayesian estimation for the PoD metric to JAGS ([Plummer (2003)](https://www.r-project.org/conferences/DSC-2003/Proceedings/Plummer.pdf)) using the rjags package [Plummer (2019)](https://cran.r-project.org/web/packages/rjags/rjags.pdf)) .


This report documents 3 additional steps in this evolution:

* build a stand-alone version of the metrics package that is specifically customized for COSEWIC criteria and status assessment processes (e.g. function arguments, default settings, input options, and outputs), and can further evolve independently of the *WSPMetrics* package.
* develop additional options for the Bayesian estimates of the *Percent Change* and *Probability of Decline* metrics, and compare their performance using test data. 
* test the package functions on non-salmon data to demonstrate its applicability for other COSEWIC species subcommittes. Sample data sets include rockfish (*Sebastes*) and swallows (*Hirundinidae*).



## Overview of Wiki Pages
