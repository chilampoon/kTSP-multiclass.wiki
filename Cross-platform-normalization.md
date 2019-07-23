To correct the dataset shift between the microarray and RNA-seq data:


1. Quantile Normalization (QN)
2. Training Distribution Matching (TDM) 
3. Nonparanormal transformation (NPN)


---
addNoise() from sdcMicro R package: https://cran.r-project.org/web/packages/sdcMicro/sdcMicro.pdf

Additional noisy datasets were created using the addNoise method from the
sdcMicro package (Templ, Kowarik & Meindl, 2015) in R on the simulated datasets by
adding a percentage of gaussian noise from 0 to 3.8% in increments of .2% (i.e. 20 levels of
increasing noise). 