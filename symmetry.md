Welcome to the symmetry wiki!

## To install the symmetry R-tool from Github using devtools:
`install.packages("devtools")`

`library(devtools)`

`install_github("marta-vidalgarcia/symmetry")`

`library(symmetry)`

***

## Importing a dataset (optional)
First import the a datasets to using the R package _geomorph_

`library(geomorph)`

For example:

`data <- readland.tps("data.tps", specID = "ID", readcurves = F)`

`A <- arrayspecs(data, landmark.number, 3)`

For information on how to import 3D GM datasets, please see Adams et al. (2017) and the associated help files in _geomorph_. 

***

## Plotting landmark pairs
If you already selected your pairs manually you can check whether this is right.
`left <- c(58, 15, 19, 21, 23, 25, 27, 31, 33, 35, 37, 43, 39, 45, 47, 49, 41, 29, 17, 6, 4, 8, 10, 12, 63, 62, 61, 60, 59, 51)`

`right <- c(57, 14, 18, 20, 22, 24, 26, 30, 32, 34, 36, 42, 38, 44, 46, 48, 40, 28, 16, 7, 5, 9, 11, 13, 56, 55, 54, 53, 52, 50)`

`sym.pairs <- cbind(left, right)`

`plot.sym(A, sym.pairs)`

![Fig.1](https://github.com/marta-vidalgarcia/symmetry/blob/master/plot.symmetry.png)

The default is the plane xz, but other planes can be selected.

`plot.sym(A, sym.pairs, sym.plane = "xy")`


## Detecting landmark pairs
If you do not know the landmark-pairing in a symmetric object, you can use the function _detect.symmetry_

`detect.symmetry(A, sym.plane = "xz", non.sym = NULL, plot = TRUE)`

### If you have any questions, please send me an email (marta.vidalga@gmail.com)
