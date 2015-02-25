For reproducibility is should be possible to clone the project and run it on a different computer. This means all paths should be relative:

- **Don't use hardcoded paths.**. 

When you invoke a script the work directory `pwd` in bash `getwd()` in R, will be the directory from which the scripts are called. It can really be a pain having to think about what would be the correct relative path for invocation of a scripts. To alleviate this pain we strongly recommend the following rule:

- **Always use paths relative to the top directory in the project.**

The idea is that we place `workflow.py` in the top directory then all scripts will be called from the top and all our paths will be correct. To make this work you should never change the work directory that is:

- **In R never call `setwd()`. In scripts avoid `cd`, if you must do so within a subshell surrounding the call with parenthesis**



### R/Rstudio

Write about projects(automatically correct wd) and knitr

### GWF