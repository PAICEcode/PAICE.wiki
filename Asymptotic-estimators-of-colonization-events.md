PAICE is designed to account for sample size by creating rarefaction curves. These curves are built by adding individual/populations and variable positions in each iteration. Then, asymptotic estimators are calculated sequentially to obtain the estimation of the number of inter-island colonization events considering both sampling variables.

# Building rarefaction curves
The most important decision is the number of replicates. In the original paper (Coello et al., [2022](https://onlinelibrary.wiley.com/doi/full/10.1111/jbi.14341)) was suggested to use five-times the number of levels for each variable. In the Cistus data provided with the R package, 37 populations were sampled, so the number of replicates (considering a five time number of levels criterion) is 185. On the other hand, this data shows 17 variable positions (18 levels because no variable position is the first level), so the number of replicates (considering a five-time number of levels criterion) is 90 replicates. However, it is important to test this value to determine the best number of replicates when colonization curves are fitted (see below) and the increase in the number of replicates also increases the computation time.

```r
rare <- rarecol(CmonsData, CmonsNetwork, replicates_field = 185, replicates_genetic = 90)
```
Additional arguments can be indicated. Argument `mode = c(1, 2)` indicates if rarefaction curves for genetic (1) or field (2) estimators are built. `monitor = FASLE` allows to turn of the console output during the execution of this function. finally, rarefaction curves can be saved into files indicating the name with the argument `file`.

# Reading rarefaction curve file
If rarefaction curves were saved into a file, use the `read.rarecol` function to read these files:

```r
rare <- read.rarecol(gen = "rare_gen.csv", field = "rare_field.csv")
```

# Asymptotic estimators
Asymptotic estimators provide an estimation of the number of colonization events accounting for sample size. This estimation is calculated first for one of the sampling variables in each level of the second variable. Then, the final asymptotic estimator is calculated for the second variable using the estimators estimated for the first variable. This process is repeated to calculate the asymptotic estimators in both directions:

```r
maxcol <- maxCol(rare)
print(maxcol)
summary(maxcol)
```
By default, `maxCol` calculates the asymptotic estimators by deleting the 5% of extreme values (`del = 0.05`) and using a 95% confidence interval (`level = 0.95`). In addition, by default, this function tries to estimate an asymptotic estimator with fewer parameters if it is not possible to do with the complete equations (`method = 1`), but it is possible to indicate to the function to not consider those replicates (`method = 0`).

## Equations
Equations for asymptotic estimators follow the Michaelis-Menten equation with  several modifications, and its parameters are shown in the object resulting from `maxCol` function when `summary` is applied.

### Field sampling
The colonization curve for field sampling is:

$$c(f) = \frac{m_{f} \cdot (f - 1)}{k_{f} + f - 1}$$

where $c(f)$ is the number of colonization as a function of field sampling, $f$ is the number of individuals/populations sampled, $m_{f}$ is the asymptote for field sampling, and $k_{f}$ is the Michaelis constant for field sampling.

Then, the field asymptotic estimator for colonization events is:

$$\lim_{f \to \inf} c(f) = m_{f}$$

### Genetic sampling
The colonization curve for genetic sampling is:

$$c(g) = \frac{m_{g} \cdot g}{k_{g} + g} + c_{0}$$

where $c(g)$ is the number of colonization as a function of genetic sampling, $g$ is the number of variable positions sampled, $m_{g}$ is the asymptote for genetic sampling, $k_{g}$ is the Michaelis constant for genetic sampling, and $c_{0}$ is the number of colonization events calculated by chorology (i.e., without genetic information).

Then, the genetic asymptotic estimator for colonization events is:

$$\lim_{g \to \inf} c(g) = m_{g} = c_{0}$$