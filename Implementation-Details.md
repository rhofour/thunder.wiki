# MLE
## Pre-process data
First, we need to center and scale the data. This is to give it mean 0 and variance 1.

## Initial estimate of Ψ
We can find this by performing linear regressions. See the 36-402 notes:
>"A reasonable and common starting-point is to do a linear regression of each feature j on all the
other features, and then set Ψ_j to the mean squared error for that regression."

## EM-algorithm
This is where most of the work is.
A good write up of the EM algorithm for FA is [here](http://www0.cs.ucl.ac.uk/staff/ucacsjp/Resources/EMAlgorithm.pdf).
The R code for doing this is [here.](https://github.com/SurajGupta/r-source/blob/master/src/library/stats/R/factanal.R)