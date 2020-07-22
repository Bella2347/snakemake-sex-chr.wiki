# Background
Old sex-linked regions can be found by looking at the genome coverage. The heterogametic sex should have about half the genome coverage on old sex-linked regions, as compared to the homogametic sex. Newer sex-linked regions can be found by a difference in heterozygsity. In the new sex-linked regions, reads from the heterogametic sex still map to the corresponding region in the homogametic sex, but the recombination has stoped in this region in the heterogametic sex, resulting in an accumulation of genetic variants in this sex. These genetic variants will appear as a higher lever of heterozygosity in this region for the heterogametic sex.


# Singletons
In the first pipeline, this heterozygosity was found by looking at the number of singletons for each sex in different windows. The number of singletons was higher for the heterogametic sex in new sex-linked regions, but this approach only works with two individuals. 

`vcftools --vcf {input} --singletons --remove-filtered-geno-all --minQ 20 --minDP 3 --stdout | awk -v OFS=\"\\t\" \'{{print $1,$2,$2+1,$3,$4,$5}}\' > {output}`

The awk code removes redundant columns.


# Allele divergence
The allele divergence is calculated separatly for the sexes in 5 kbp windows. Then a custom python script is used [matchScaffold2chr_snp.py](https://github.com/Bella2347/snakemake-sex-chr/blob/master/code/matchScaffold2chr_snp.py) to generate the output format, then the ratio between the heterogametic and homogametic sex are calculated with the same R-script as for the genome coverage data. 

`vcftools --vcf {input} --window-pi 5000 {params.keep_indv} --remove-filtered-geno-all --minQ 20 --minDP 3 --stdout > {output}`


# Allele frequency
The allele frequency is also calculated separatly for each sex and is then filtered to only keep sites that have an allele frequency between 0.4 and 0.6 (not optimized range) using the python script [filter_allFreq.py](https://github.com/Bella2347/snakemake-sex-chr/blob/master/code/filter_allFreq.py). In [this document](https://github.com/Bella2347/snakemake-sex-chr/blob/master/alleleFrequency.sh) one can see which commands are used to calculate the allele frequency. To the latest version of the pipeline, the allele frequency is also calculated (commmit: 93de9b3). The calculations are similar to those used for singletons.


# Difference in heterozygosity
The difference in heterozygosity is calculated in a similar way to allele frequency and singletons. For each site, the proportion of heterozygot individuals for each sex is calculated, and then the difference between the sexes. If there is no difference in heterozygosity, we expect a value around 0. A value below 0 indicates more heterozygosity in the homogametic sex and a value above 0 indicates more heteroxygosity in the heterogametic sex. 

With the script [calculate_prop_heterozygosity.py](https://github.com/Bella2347/snakemake-sex-chr/blob/master/code/calculate_prop_heterozygosity.py) the difference in heterozygosity is calculated from a filtered VCF-file. The other methods also filter the variants before calculations, but no filtered VCF is saved, this have been added to the pipeline. 

# Comparing the different methods

![AlaArvIT](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArvIT.diffHet.allFreq.allDiv.circlize.png)
Figure 1. Here are the three different approaches shown using six Italian skylark samples. What we can see is that the allele divergence method does not work and the two others work about the same and gives clear results. 