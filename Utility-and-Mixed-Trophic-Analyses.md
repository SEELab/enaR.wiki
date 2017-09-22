This page illustrates how to use the _enaUtility()_ and _enaMTI()_ functions to find the integral or net impact of one species on another.  These also characterize the resultant qualitative relationships.  

## Preparations
The first step is to prepare the workspace.

    rm(list = ls())
    library(enaR)
    library(network)

## Load Model
Then we can load the library of models and select one to use for this illustration.

    # load data
    data(enaModels)        # load library of Ecosystem Networks
    names(enaModels)       # view model names
    NET <- enaModels[[9]]  # select the oyster NET
    ssCheck(m)

## Utility Analysis
Next, we apply the utility network analysis.

    > u <- enaUtility(m)  # perform the ENA flow analysis
    > attributes(u)
    $names 
    [1] "D"               "SD"              "U"               "Y"              
    [5] "SY"              "Relations.Table" "ns"             

We can examine the througflow scaled integral utility matrix


    > show(u$Y)  # dimesionalized integral utiilty matrix
                       Filter Feeders  Microbiota   Meiofauna Deposit Feeders
    Filter Feeders         34.5516009  3.21636398  1.76164548     0.002615238
    Microbiota              2.9290686  6.05912271  0.01745223     1.096717767
    Meiofauna               0.5320225 -1.63465748  8.02036899     0.417444025
    Deposit Feeders        -1.1206475 -0.49779890 -0.47764506     2.286340165
    Predators              -0.4863857  0.05982146  0.04660642    -0.154354794
    Deposited Detritus     -9.2412030  4.47185597  2.43467798     0.166693897
                        Predators Deposited Detritus
    Filter Feeders      0.2895772         9.44904264
    Microbiota          0.1746756        -4.31441404
    Meiofauna           0.0469263        -0.79970117
    Deposit Feeders     0.1216204         1.45166081
    Predators           0.6693019        -0.02101919
    Deposited Detritus -0.2985165        13.34522178

The related sign matrix is

    > show(u$SY)  # the sign matrix assoicated with U
                       Filter Feeders Microbiota Meiofauna Deposit Feeders
    Filter Feeders     "+"            "+"        "+"       "+"            
    Microbiota         "+"            "+"        "+"       "+"            
    Meiofauna          "+"            "-"        "+"       "+"            
    Deposit Feeders    "-"            "-"        "-"       "+"            
    Predators          "-"            "+"        "+"       "-"            
    Deposited Detritus "-"            "+"        "+"       "+"            
                       Predators Deposited Detritus
    Filter Feeders     "+"       "+"               
    Microbiota         "+"       "-"               
    Meiofauna          "+"       "-"               
    Deposit Feeders    "+"       "+"               
    Predators          "+"       "-"               
    Deposited Detritus "-"       "+"               

These elements are essentially intermediate results.  The "Relations.Table" summarizes the key results


    > u$Relations.Table
                     From                 To Direct Integral changed
    1      Filter Feeders     Filter Feeders  (0,0)    (+,+)       *
    2      Filter Feeders         Microbiota  (0,0)    (+,+)       *
    3      Filter Feeders          Meiofauna  (0,0)    (+,+)       *
    4      Filter Feeders    Deposit Feeders  (0,0)    (+,-)       *
    5      Filter Feeders          Predators  (+,-)    (+,-)       -
    6      Filter Feeders Deposited Detritus  (+,-)    (+,-)       -
    7          Microbiota         Microbiota  (0,0)    (+,+)       *
    8          Microbiota          Meiofauna  (+,-)    (+,-)       -
    9          Microbiota    Deposit Feeders  (+,-)    (+,-)       -
    10         Microbiota          Predators  (0,0)    (+,+)       *
    11         Microbiota Deposited Detritus  (-,+)    (-,+)       -
    12          Meiofauna          Meiofauna  (0,0)    (+,+)       *
    13          Meiofauna    Deposit Feeders  (+,-)    (+,-)       -
    14          Meiofauna          Predators  (0,0)    (+,+)       *
    15          Meiofauna Deposited Detritus  (-,+)    (-,+)       -
    16    Deposit Feeders    Deposit Feeders  (0,0)    (+,+)       *
    17    Deposit Feeders          Predators  (+,-)    (+,-)       -
    18    Deposit Feeders Deposited Detritus  (+,-)    (+,+)       *
    19          Predators          Predators  (0,0)    (+,+)       *
    20          Predators Deposited Detritus  (+,-)    (-,-)       *
    21 Deposited Detritus Deposited Detritus  (0,0)    (+,+)       *
    
Several whole network metrics are derived from this information.

    > u$ns
                 lam1D relation.change.F synergism.F mutualism.F
    r.change 0.8991676              61.9    4.915298    2.272727
    
The synergism.F parameter is a cost-benefit ratio.  When it is greater than 1, it indicates that there is more integral positive utility in the system than negative utility.  The mutualism parameter is a similar ratio.  When it is greater than 1 in indicates that there are more integral positive relationships in the network than negative ones.      
 


## Mixed Trophic Impacts