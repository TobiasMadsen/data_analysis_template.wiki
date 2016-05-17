For reproducibility is should be possible to clone the project and run it on a different computer. This means that all paths should be relative:

- **Don't use hardcoded paths.**

You can see the current work directory in bash by calling `pwd`. Similarly in R you can call `getwd()`. When you invoke an R script or a shell script the work directory will be the directory from which the script is called. Thus path have to be relative to where the script is going to be called and not to the location of the script. To alleviate the pain of deciding where the scripts are supposed to be run, we enforce the simple rule that all scripts are to be called from the top directory of the project. Therefore:

- **Always use paths relative to the top directory in the project.**

The idea is that we place `workflow.py` in the top directory then all scripts will be called from the top directory and all our paths will be correct. To make this work you should never change the work directory:

- **In R never call `setwd()`. In scripts avoid `cd`, if you must, do so within a subshell surrounding the call with parenthesis**

### R/Rstudio

Write about projects(automatically correct wd) and knitr

### GWF