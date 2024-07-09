The minimum number of colonization events calculated with PAICE is based on the haplotype distribution. This approach calculates the number of colonization events required to explain the observed haplotype distribution in the island-like system. To perform it, use the `colonization` function:

```r
col <- colonization(CmonsData, CmonsNetwork)
print(col)
summary(col)
```

<img src="https://github.com/PAICEcode/PAICE/assets/47033657/5b461b23-a92d-414e-9245-b06ffc4df9bf" width="400"/>

*Types of colonization events according to Coello et al. ([2022](https://doi.org/10.1111/jbi.14341))*