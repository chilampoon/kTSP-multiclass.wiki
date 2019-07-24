Based on this paper: [Cross-platform normalization of microarray and RNA-seq data for machine learning applications](https://peerj.com/articles/1621/)

_**Note that this paper used these methods to normalize RNA-seq data, i.e. they only trained models in microarray data then tested on RNA-seq. So what about the reverse direction?**_


⇥ To correct the dataset shift between the microarray and RNA-seq data:

### 1. Quantile Normalization (QN)
Quantile normalization makes it possible to ensure that two datasets are drawn from the
same distribution. Given a reference distribution, a target distribution is normalized by
replacing each of its values by the value of the variable with the same rank in the reference
distribution.


### 2. Feature specific quantile normalization (FSQN)

What's the difference between FSQN & QN?


### 3. Training Distribution Matching (TDM)
TDM establishes a relationship between the spread of the middle half of the the
training data and the extremal values, then transforms the test data to have that same
relationship. It determines the ratio of the spread above the third quartile to the IQR of the
training data and then uses this to bound the maximum value in the testing data (i.e. it
determines the number of IQRs that can be fit between the third quartile and the
maximum value). The equivalent is done for the ratio of the spread below the first quartile
and the IQR of the training data, but this value is not allowed below zero. Finally, each
value is mapped into a range from the minimum of the training data to the maximum of
the training data (in the inverse-log space) and log2 transformed

### 4. Nonparanormal transformation (NPN)
The [nonparanormal](http://jmlr.csail.mit.edu/papers/volume10/liu09a/liu09a.pdf) was designed to be used as part of an improved graphical lasso that
first transforms variables to univariate smooth functions that estimate a Gaussian copula
and which have been Winsorized to reduce variance.

> It's good to remove platform differences (e.g. microarray and RNA-seq of same samples), but not quite works for more realistic inter-study differences

> NPN will scale the data to a standard normal distribution, I think it's better to use another method.


---
addNoise() from sdcMicro R package: https://cran.r-project.org/web/packages/sdcMicro/sdcMicro.pdf

Additional noisy datasets were created using the addNoise method from the
sdcMicro package (Templ, Kowarik & Meindl, 2015) in R on the simulated datasets by
adding a percentage of gaussian noise from 0 to 3.8% in increments of .2% (i.e. 20 levels of
increasing noise). 