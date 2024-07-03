# Preparing your files
Two data files are required to run PAICE. Example files for both types are provides in the R package (examples from *Cistus monspeliensis* in the Canary Islands extracted for Coello et al. [2021](https://onlinelibrary.wiley.com/doi/abs/10.1111/jse.12570)).

## Haplotype distribution ranges
The haplotype distribution data frame can be created with a CSV fiile and loaded into R. This file has to have one row per population and the following columns:
1. The first column indicates the island name (used to aggregate occurrences by island).
2. The second column indicates the population name.
3. The following columns are the detected haplotypes. It is important to create haplotypes without occurrences for missing/unsampled haplotypes.

Example file is available in the R package with the name `CmonsData`:

```r
print(CmonsData)
```

## Haplotype network
The haplotype network data frame can be create with a CSV file loaded into R. This file has to have one row per haplotype (including missing/unsampled haplotypes) and three columns:
1. The haplotype name.
2. The ancestral haplotype of this haplotype.
3. The position in the alignment responsible of this haplotype.

```r
print(CmonsNetwork)
```