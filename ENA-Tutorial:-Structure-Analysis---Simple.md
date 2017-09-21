This page illustrates how to use the _enaStructure()_ function to find selected structural properties of a network model. 

The first step is to prepare the workspace.

    rm(list = ls())
    library(enaR)
    library(network)

Then we can load the library of models and select one to use for this illustration.

    # load data
    data(enaModels)        # load library of Ecosystem Networks
    names(enaModels)       # view model names
    NET <- enaModels[[9]]  # select the oyster NET

Next, we apply the structural network analysis.

    > s <- enaStructure(NET)
    > attributes(s)
    $names
    [1] "A"  "ns"

The s data object contains two objects: the adjacency matrix A and a vector of network statistics called ns.

    > show(s$A)
                       Filter Feeders Microbiota Meiofauna Deposit Feeders
    Filter Feeders                  0          0         0               0
    Microbiota                      0          0         1               1
    Meiofauna                       0          0         0               1
    Deposit Feeders                 0          0         0               0
    Predators                       0          0         0               0
    Deposited Detritus              0          1         1               1
                       Predators Deposited Detritus
    Filter Feeders             1                  1
    Microbiota                 0                  0
    Meiofauna                  0                  1
    Deposit Feeders            1                  1
    Predators                  0                  1
    Deposited Detritus         0                  0

    > show(s$ns)
         n  L         C LD      ppr    lam1A mlam1A      rho         R        d
    [1,] 6 12 0.3333333  2 2.147899 2.147899      1 2.147899 0.4655712 0.147899
         no.scc no.scc.big      pscc
    [1,]      2          1 0.8333333

