PAICE can plot rarefaction curves and asymptotic estimators once they are calculated. The example data `CmonsRare` (rarefaction curves for _Cistus monspeliensis_ in the Canarian archipelago) is used on this page to plot results.

# Rarefaction curves
Rarefaction curves can be plotted in an interactive way (i.e., a click in the graphical area of R is required to change between the first and the second plot). To draw both plots at the same time divide the graphical area:

```r
par(mfrow = c(1, 2))
plot(CmonsRare)
```
<img src="https://github.com/PAICEcode/PAICE/assets/47033657/a19ab6d0-b809-4794-9af7-c2012bf43d7e" width="800"/>

# Asymptotic estimators
Asymptotic estimators can be plotted using the estimation made by `maxCol`:

```r
m <- maxCol(CmonsRare)
plot(m)
```

<img src="https://github.com/PAICEcode/PAICE/assets/47033657/f261e628-6c3c-40f5-b5d6-23efe7aecd4c" width="800"/>

