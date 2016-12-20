The vignette provided inside DSsim runs a number of simulations to investigate how varying the truncation distance affects the estimates of animals abundance.

1. The first set of simulations generate data assuming a simple half-normal detection function. They then allow DSsim to choose between a half-normal and hazard rate detection function to achieve the best fit based on minimum AIC. These simulations are repeated for 3 different truncation distances.

2. The second set of simulations generate data assuming hale the population are male and half are female. Males are assumed to be more detectable than females. Again distance is only allowed to choose between a half-normal and hazard rate detection function to achieve the best fit based on minimum AIC. These simulations are repeated for 5 different truncation distances to examine the concept of pooling robustness and whether it is affected by truncation distance.

3. The final set of simulations again generate data assuming hale the population are male and half are female assuming males are more detectable. However, at the analysis stage DSsim fits a detection function model with sex as a covariate. These simulations are also repeated for 5 different truncation distances. They assess the results based both on abundance estimates and whether the original detection function parameter can be obtained from the simulated data. The latter requires a slightly more complex simulation setup.

To access the vignette, open R and use the following code:

```
library(DSsim)
vignette("Investigating_Covariates_and_Truncation", package = "DSsim")
```