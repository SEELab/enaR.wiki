# Exercise #1 - Getting started with enaR
# ISEM2019 ENA Tutorial, Sept. 2019
#
# S.R. Borrett
# ------------------------------------------

# --- preliminaries ---
rm(list = ls())  # clear the working memory

library(enaR)    # load the enaR package (assumes its installed)
library(sna)

# --- LOAD a model from the model library -------------------------

data(enaModels)  # load the model library - 100 models
names(enaModels) # show list of model names (see vignette for model information)

m <- enaModels[[9]]  # Select the 9th model from the list -- the Oyster Reef Model
show(m)              # display summary information about the model

# --- extract selected model information (demonstration) ----------

### Descriptive Statistics
n = network.size(m)       # return the number of nodes
L = network.edgecount(m)  # number of edges (links)
C = network.density(m)    # density or connectance

m%v%'vertex.names'  # show the node (vertex) names

u <- unpack(m)      # use enaR unpack function to extract the core
                    # model data from the network data object.
show(u)

u$F                 # this extract the internal flow matrix

as.matrix(m)        # returns the adjacency matrix
as.matrix(m, attrname = "flow")  # returns the flow matrix
                                 # (alternative method to get the
                                 # flow matrix

Fhat <- as.extended(m)   # extended flow matrix (what Ulanowicz calls T)
show(Fhat)

# Geodesic Distance
geodist(m)       # returns counts of geodesics and length of geodesics
                                        # ignores edge weights
# -- DEGREE --
# - Local
degree(m, cmode = "indegree")
degree(m, cmode = "outdegree")
degree(m, cmode = "freeman")  # total


# ==================================================================
# --- Visualize (plot) the network ---------------------------------

## Simple ----
# Set the random seed to control plot output
set.seed(2)
# Plot network data object (uses plot.network)
plot(m)

## More detailed ----
# Set colors to use
my.col <- c('red','yellow',rgb(204,204,153,maxColorValue=255),'grey22')
# Extract flow information for later use.
F <- as.matrix(m,attrname='flow')
# Get indices of positive flows
f <- which(F!=0, arr.ind=T)

opar <- par(las = 1,
            bg = my.col[4],
            xpd = TRUE,
            mai = c(1.02, 0.62, 0.82, 0.42))
# Set the random seed to control plot output
set.seed(2)
plot(m,
     vertex.cex = log(m%v%'storage'),  ## Scale nodes with storage
     label = m%v%'vertex.names',      ## Add node labels
     boxed.labels = FALSE,
     label.cex = 0.65,
     vertex.sides = 45, ## Make rounded nodes
     edge.lwd = log10(abs(F[f])),  ## Scale arrows to flow magnitude
     edge.col = my.col[3],
     vertex.col = my.col[1],
     label.col = 'white',
     vertex.border = my.col[3],
     vertex.lty = 1,
     xlim = c(-4,1),
     ylim = c(-2,-2))

 rm(opar) ## Lastly, remove changes to the plotting parameters


# ======= ---- Apply Selected ENA Algorithms ---- ======= #
# please refer to the enaR vignette for more information about results returned.

### Structural analysis
St <- enaStructure(m)  # apply structural analysis to model m
attributes(St)         # list the resultant objects in St
show(St$ns)            # show (print to screen) the vector of structural network statistics (metrics, indicators)

### Flow Analysis
ssCheck(m) #  is the model at steady state?
# m = balance(m)
                 # if the model is not at steady-state, use balance to
                 # automatically balance the model
F <- enaFlow(m)
attributes(F)
show(F$T)        # throughflow vector
show(F$N)        # output-oriented integral flow matirx
show(F$ns)       # vector of network statistics (metircs, indicators)

# plot throughflow centrality
o <- order(F$T, decreasing = TRUE)   # find rank order of the T vector
opar <- par(las = 2, mar = c(9, 4, 1, 1))
barplot(F$T[o], col = "orange", border = NA,
        ylab = "Throughflow",
        ylim = c(0, 50),
        main = "Throughflow Centrality")
abline(h = seq(10, 50, by = 10), col = "white")
rm(opar)

### Storage Analysis
S <- enaStorage(m)
attributes(S)
show(S$Q)
show(F$ns)


### Utility Analysis
U <- enaUtility(m)
attributes(U)
show(U$Relations.Table)

### Mixed Trophic Impacts
mti <- enaMTI(m)
attributes(mti)
show(mti)

mti <- enaMTI(m, eigen.check = FALSE)
attributes(mti)
show(mti)

### Control Analysis
C <- enaControl(m)
attributes(C)

opar <- par(las = 3, mar = c(10,4, 1, 1))   # set plotting parameters
barplot(C$sc, border = NA, col = "black", main = "Systems Control Vector")   # plot the systems control vector

### Trophic Aggregations
ta <- enaTroAgg(m)
TL <- ta$ETL        # if m is a food web, then TL are the weighted or effective trophic levels.

opar <- par(las = 1, mar = c(10,4,1,1))
bp <- barplot(TL,
              border = NA,
              col = "purple",
              ylab = "Effective Trophic Level",
              ylim = c(0, ceiling(max(TL)))
              )
text(bp, - 0.1, labels = m%v%'vertex.names', las = 3, srt = 45, adj = 1, xpd=TRUE)
rm(opar)


### Get Whole-Network Statistics (metrics, indicators) from all ENA algorithms

ns <- get.ns(m)

#Get Focus Set: Ecosystem Management

focus <- c("n", "C", "TST", "APL", "FCI", "IFI", "ASC", "ASC.CAP", "robustness")
ns[focus]

meanTrophicLevel(m)
