PAICE is designed to account sample size by creatin rarefaction curves. This curves are built by adding individual/populations and varaible positions in each iteration. Then, asymptotic stimators are calculated sequencially to obtain the estimation of the number of inter-island colonization events considering both sampling variables.

# Building of rarefaction curves
The most important decision is the number of replicates. In the original paper (Coello et al., [2022](https://onlinelibrary.wiley.com/doi/full/10.1111/jbi.14341)) was suggested to use five times the numbers of levels for each variable. In the Cistus data provided with the R package, 37 populations were sampled, so the number of replicates (considering a five time number of levels criterion) is 185. On the other hand, this data shows 17 variable positions (18 levels because of no variable position is the first level), so the number of replicates (considering a five time number of levels criterion) is 90 replicates. However, it is important to test this value to determine the best number of replicates when colonization curves are fitted (see below) and the increase of number of replicates also increase the computation time.

```r
rare <- rarecol(CmonsData, CmonsNetwork, replicates_field = 185, replicates_genetic = 90)
```
Additional arguments can be indicated. Argument `mode = c(1, 2)` indicates if rarefaction cuves for genetic (1) or field (2) estimators are built. `monitor = FASLE` allows to turn of the console output during the execution of this function. finally, rarefaction curves can be save into files indicating the name with the argument `file`.

# Reading rarefaction curve file
If rarefaction curves were saved into a file, use the `read.rarecol` function to read these files:

```r
rare <- read.rarecol(gen = "rare_gen.csv", field = "rare_field.csv")
```