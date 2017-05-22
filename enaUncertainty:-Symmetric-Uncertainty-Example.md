The simplest way to apply the enaUncertainty function is to assume a single symmetric percent of variation around each network flow (see example).  However, in some cases the user might want to specify differing amounts of flow uncertainty for each model flux.  For example, the user might want to set the flow uncertainty level to match something like the estimated standard deviation of the flow or perhaps the 95% confidence interval.  The key is that in this example we will set a symmetric range of flow values for each flow that the enaUncertainty function will then use to explore/sample the space of plausible models.  

The first step in this example is to set prepare the workspace.

    rm(list = ls())
    library(enaR)