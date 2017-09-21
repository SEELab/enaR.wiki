This tutorial illustrates how to use the enaR package to perform a selected structural analyses on an ecosystem model.  As in previous tutorials, the first step is to prepare the workspace as follows

    rm(list = ls())
    library(enaR)
    library(network)

Next we will load and select a model to analyze 

    # load data
    data(enaModels)        # load library of Ecosystem Networks
    names(enaModels)       # view model names
    NET <- enaModels[[9]]  # select the Cone Spring model and save it as NET

This gives us a model to analyze.  If you have your own model to analyze, you can use it instead.

As a first step in our analysis, lets find the size of the network, the number of edges, its conductance or network density, and a metric called link density.

    # --- NETWORK DESCRIPTIVE STATISTICS ---
    # example analyses
    n = network.size(NET)       # number of nodes
    L = network.edgecount(NET)  # number of edges (links)
    C = L/n^2                      # connectance
    LD = L/n                       # link density (average links per node)

    > ns = c("n"=n, "L"=L, "C"=C, "LD"=LD)            # create a summary vector of the network statistics
    > show(ns)
             n          L          C         LD 
     6.0000000 12.0000000  0.3333333  2.0000000 

This tells us that the Cone Spring model has 6 nodes and an edge density of 0.33.  On average, there are two edges per node in the network.  

We can use tools from the network package to learn more about the graph. For example we can find the geodesic distance between each of the nodes (ignoring edge weights).  

    > # -- DISTANCE ---
    > geodist(NET)       # returns counts of geodesics and length of geodesics
    $counts
         [,1] [,2] [,3] [,4] [,5] [,6]
    [1,]    1    1    1    1    1    1
    [2,]    0    1    1    1    1    2
    [3,]    0    1    1    1    1    1
    [4,]    0    1    1    1    1    1
    [5,]    0    1    1    1    1    1
    [6,]    0    1    1    1    1    1

    $gdist
         [,1] [,2] [,3] [,4] [,5] [,6]
    [1,]    0    2    2    2    1    1
    [2,]  Inf    0    1    1    2    2
    [3,]  Inf    2    0    1    2    1
    [4,]  Inf    2    2    0    1    1
    [5,]  Inf    2    2    2    0    1
    [6,]  Inf    1    1    1    2    0



  

