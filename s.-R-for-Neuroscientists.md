## [Package ‘fmri’](https://cran.r-project.org/web/packages/fmri/fmri.pdf)
**What is this?**
Description from site: Contains R-functions to perform an fMRI analysis as described in           
Polzehl and Tabelow (2019) <DOI:10.1007/978-3-030-29184-6>,      
Tabelow et al. (2006) <DOI:10.1016/j.neuroimage.2006.06.029>,     
Polzehl et al. (2010) <DOI:10.1016/j.neuroimage.2010.04.241>,     
Tabelow and Polzehl (2011) <DOI:10.18637/jss.v044.i11>.     
           
Cool functions from package:

1. **read.NIFTI()**: Read fMRI data from NIFTI file(s)
1. **setmask()**: Add or replace mask in an fmridata object
1. **oro2fmri()**/**fmri2oro()**: Convert Between fmridata and oro.nifti
1. **cutroi()**: This functions cuts a region-of-interest (ROI) from input data
1. **fmri.cluster()**: Cluster thresholding
1. **fmri.design ()**: Return a design matrix for a linear model with given stimuli and possible polynomial drift terms
1. **fmri.designG()**: This function returns a design matrix for multi-subject fMRI data to fit a Linear Mixed-effects
Model (one-stage procedure) with given stimuli, polynomial drift terms and a set of known population parameters
1. **fmri.lmePar()**: Group maps are directly estimated from the BOLD time series data of all subjects using lme from
R package nlme to fit a Linear Mixed-effects Model with temporally correlated and heteroscedastic
within-subject errors. Voxel-wise regression analysis is accelerated by optional parallel processing
using R package parallel
1. **fmri.metaPar()**: Linear Mixed-effects Meta-Analysis model for fMRI data
1. **fmri.pvalue()**: P-values
1. **plot.fmripvalue()**: Visualize fMRI p-value maps