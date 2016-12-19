This simulation demonstrates a nested point transect design developed to investigate acoustic survey techniques using two different types of detector. Acoustic detectors which can determine distance are very expensive to make and deploy but simple detectors cannot determine the distance detections were made at.

This simulation therefore implements a design using a combination of these detectors. The distances collected from the complex detectors are used to fit the detection function while the encounter rate is obtained from all detectors.

It is important to understand that to replicate reality truncation distances should be very large (where probability of detection is extremely low) as it will not be possible when carrying out the actual surveys to determine which detections on the simple detectors are within a truncation distance and which are not. 

```
# load DSsim
library(DSsim, quietly = TRUE)

# Set seed so reproducible
set.seed(285)

# Create a two strata study area
poly1 <- data.frame(x = c(0,0,100,100,0), y = c(0,100,100,0,0))
poly2 <- data.frame(x = c(200,200,300,300,200), y = c(10,110,110,10,10))
coords <- list(list(poly1), list(poly2))
region <- make.region(coords = coords)
plot(region)

# Create a constant density surface
density <- make.density(region)
plot(density, style = "blocks")
plot(region, add = TRUE)

# Make population with 500 individuals in each strata
pop.desc <- make.population.description(region, 
                                        density, 
                                        N = c(500,500), 
                                        fixed.N = TRUE)

# Make the detectability description
detect <- make.detectability(key.function = "hn", 
                             scale.param = 5, 
                             truncation = 15)

# Define the survey design
# Strata 1 - will have a spacing of 15 and 3 spaces between complex detectors
# Strata 2 - will have a spacing of 20 and 2 spaces between complex detectors
design <- make.design(transect.type = "point", 
                      design.details = "nested", 
                      spacing = c(15,20), 
                      design.axis = c(0, 0), 
                      nested.space = c(3,2))

# Generate some example transects
transects <- generate.transects(design, region = region, silent = TRUE)
plot(region)
# Purple triangles are complex detectors (record distances)
# Blue circles are simple detector (do not record distances)
plot(transects)

# Define the analyses
analyses <- make.ddf.analysis.list(dsmodel = list(~cds(key = "hn", formula = ~1)), 
                                   method = "ds", 
                                   truncation = 15)

# Create the simulation
point.sim <- make.simulation(reps = 999, 
                             single.transect.set = FALSE, 
                             region.obj = region, 
                             design.obj = design, 
                             population.description.obj = pop.desc, 
                             detectability.obj = detect, 
                             ddf.analyses.list = analyses)
```
