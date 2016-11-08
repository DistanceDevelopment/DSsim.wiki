```
#Load DSsim
library(DSsim)

# Create coordinates for a 1000 by 1000 km study region
coords <- list()
coords[[1]] <- list(data.frame(x = c(0, 0 , 1000, 1000, 0), 
                               y = c(0, 1000, 1000, 0, 0))) 

# Create survey region
region <- make.region(coords = coords, units = "km")
plot(region)

# Create flat density surface
density <- make.density(region)
plot(density)
plot(region, add = TRUE)

# Create a population of 2000, need to give it non default region and density
pop.desc <- make.population.description(region, density, N = 2000)

# Define detectability
detect <- make.detectability(scale.param = 20, truncation = 60)

# specify design
design <- make.design("point")

# Define analysis
analyses <- make.ddf.analysis.list(truncation = 60)

# Put everything together as a simulation
sim <- make.simulation(999, 
                       region.obj = region, 
                       population.description.obj = pop.desc, 
                       detectability.obj = detect, 
                       design.obj = design, 
                       ddf.analyses.list = analyses)

# Let's set a seed to check our results match
set.seed(735)

# Check the setup
check.sim.setup(sim)

```
plot here
```

# Run the simulation
sim <- run(sim, run/run.parallel = TRUE, max.cores = 4)

# View the results
summary(sim)

```