# Sucrose transport
[](https://github.com/seki-design/sucrose-transport/README.md)

## Flow
[](https://github.com/seki-design/sucrose-transport/README.md#flow)
This repository contains a Mathematica script for the numerical simulation of plant root growth described in the paper "(the title will be shown after publication)."  The script consists of four parts: (1) data loading, (2) model loading, (3) parameter fitting, and (4) output.

### 1. Data loading
[](https://github.com/seki-design/sucrose-transport/README.md#flow-1-data-loading)
Data of wild-type (WT), AHA3 overexpressing plants (OX), and _cca1/lhy_ mutants (MT) will be inputted and outputted as the first, the second, and the third element, respectively, of each list variable.
The variable "gRoot" consists of root lengths of 24 WT, 22 OX, and 21 MT measured 6 times.

### 2. Model loading
[](https://github.com/seki-design/sucrose-transport/README.md#flow-2-model-loading)
The model described in Ohara and Satake (2017, _Front. Plant Sci._ 8:1859) was replicated.
The variable "nDayBegin" specifies the day after germination on which a plant begins to grow using photosynthetic products made by itself.
The variables "nT" and "nY" specify the numbers of tube and sink (root) parts, respectively, though they were fixed to ones in all simulations in the present simulations.  The variable "setG", "setT", and "setY" contain IDs of all source, tube, and sink (root) parts, respectively, and "setN" contains IDs of all parts.  The dictionary-like variable "typeof" is a list with which we can get information on the type of _i_-th part.  The variable "systNDSolve"  consists of differential equations for sucrose concentration of sap in each part, sucrose amount unloaded in each sink part, and size of each sink (i.e., root length).
We will override values for parameter "a" (photosynthetic efficiency), and estimated values for "$\lambda$" (conversion rate from sucrose to growth).  For OX and MT, values for "$\eta$G" (sucrose loading rate at the source), and "$\eta$Y" (sucrose unloading rate at the sink).
See Ohara and Satake (2017) for definition of the other parameters.

### 3. Parameter fitting
[](https://github.com/seki-design/sucrose-transport/README.md#flow-3-parameter-fitting)
Firstly, the best-fit value for "$\lambda$" (conversion rate from sucrose to growth) is estimated with WT data (the first element of list variable "gRoot"). Secondly, the best-fit values for "$\eta$G" (sucrose loading rate at the source) of OX and MT are independently obtained with OX and MT data (the second and third elements of list "gRoot") , respectively. Lastly, those for "$\eta$Y" (sucrose unloading rate at the sink) are calculated.  In each fitting, four error-minimizing methods are independently performed, and the best result was saved.  The above process are repeated using various values for "a" (photosynthetic efficiency).

### 4. Output
[](https://github.com/seki-design/sucrose-transport/README.md#flow-4-output)
The best-fit results are saved in csv file.

## Usage
[](https://github.com/seki-design/sucrose-transport/README.md#usage)
The script is designed to be run in Mathematica 13.
