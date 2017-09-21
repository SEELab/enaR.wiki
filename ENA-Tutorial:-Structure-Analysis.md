This tutorial illustrates how to use the enaR package to perform a selected structural analyses on an ecosystem model.  As in previous tutorials, the first step is to prepare the workspace as follows

    rm(list = ls())
    library(enaR)
    library(network)

Next we will load and select a model to analyze 

    # load data
    data(enaModels)        # load library of Ecosystem Networks
    names(enaModels)       # view model names
    NET <- enaModels[[9]]  # select the oyster model and save it as NET


