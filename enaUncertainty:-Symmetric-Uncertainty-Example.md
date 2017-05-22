# Use Uncertainty Analysis to Sample Plausible Models

The simplest way to apply the enaUncertainty function is to assume a single symmetric percent of variation around each network flow (see example).  However, in some cases the user might want to specify differing amounts of flow uncertainty for each model flux.  For example, the user might want to set the flow uncertainty level to match something like the estimated standard deviation of the flow or perhaps the 95% confidence interval.  The key is that in this example we will set a symmetric range of flow values for each flow that the enaUncertainty function will then use to explore/sample the space of plausible models.  

The first step in this example is to set prepare the workspace and then load the data

    #prepare workspace
    rm(list = ls())  # clear working memory
    library(enaR)    # ensure that the enaR library is loaded

    # load data
    data(troModels)     # load the set of trophic models distributed with the enaR package
    m = troModles[[6]]  # select the 6th model, which is the cone spring model (Kay et al. 1989; from Tilly)

We then need to provide the information that required for the uncertainty function, including the uncertainty data.  Notice in the example that the uncertainty data for the flows is built into a separate data frame in sparse matrix format for each of the model internal _flows_, and boundary _inputs_, _exports_, and _respirations_. 

    # internal flows
    f.rows=c(1,2,2,3,3,4,5,5)  # starting node
    f.cols=c(5,3,5,4,5,5,2,3)  # ending node
    f.vals=c(2220.25,18.75,400,92.5,50,41.75,1301.25,577.25)  # uncertainty values
    f.df=data.frame(f.rows, f.cols, f.vals)  # construct the data frame.

    # inputs
    z.rows=c(1,5) # node number of nodes with inputs
    z.vals=c(2796,158.75)  # input flow values (assumed greater than originally observed values)
    z.df=data.frame(z.rows, z.vals)

    # exports
    e.rows=c(1,2,5)
    e.vals=c(75,63.75,215)
    e.df=data.frame(e.rows, e.vals)

    #respirations
   r.rows=c(1,2,3,4,5)
   r.vals=c(500.75,818.75,453.5,50.75,777.25)
   r.df=data.frame(r.rows, r.vals)

Notice that the internal flows uncertainty data frame has three columns: the starting node of the flow, the ending node of the flow, and the positive flow amount, which will serve as the upper limit of the flow in the sampled models, and the difference between this value and and the original will be used to create the lower limit.  Here, the function is assuming that the uncertainty amount provided is larger than the original model.  The _inputs_, _exports_, and _respriations_ uncertainty data frames have two columns: the node effected and the flow amount, which is applied in the same manner as the internal flows.  

We can then call the enaUncertainty function to find a set of plausible models for the system given the specified flow uncertainty.  

    # specify uncertainty function parameters 
    iter = 100 # the number of plausible models to return
    
    # conduct the uncertainty analysis.
    plausible.sym <- enaUncertainty(x = m, type = "sym", iter = iter,
    F.sym = f.df,  z.sym = z.df, e.sym = e.df, r.sym = r.df)
    length(plausible.sym)  # should be equal to iter.

Notice that when this code is executed properly, you may still get a warning message from the limSolve package (called from within the enaUncertainty function) that states the following:
 
Warning message:
In lsei(E = E, F = F, G = G, H = H) : No equalities - setting type = 2

This is ok, and does not indicate a problem with the code's execution. 

We can always check to make sure that the plausible models generated are at steady-state using the following, which we expect to evaluate to zero indicating that all of the models were generated and were balanced.

    iter-length(which(unlist(lapply(plausible.sym, ssCheck))==TRUE)) # number of unbalanced models
  
# Applying Selected ENA
