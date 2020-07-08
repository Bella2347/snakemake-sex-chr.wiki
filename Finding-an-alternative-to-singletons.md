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
The allele frequency is also calculated separatly for each sex and is then filtered to only keep sites that have an allele frequency between 0.4 and 0.6 (not optimized range). 


# Proportion of heterozygosity at each site


# Comparing the different methods

![2sampAlt2singletons](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArv.singletons.hetSites.allFreq.allDiv.circlize.png)
Figure 1. Here are the four different approaches shown using two skylark samples (female: QL-1681-19_S46_L006, male: QL-1681-21_S47_L006). All approaches works well in this case.

![multipleSamplesAlt2Singletons](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArv.hetSites0508.allFreq.allDiv.circlize.png)
Figure 2. Three approaches on six skylark samples (SJ-2333-Aarv-043-NL_S13_L001, SJ-2333-Aarv-052-NL_S3_L001, SJ-2333-Aarv-313-NL_S14_L001, SJ-2333-Aarv-249-IT_S21_L002, SJ-2333-Aarv-252-IT_S23_L002, SJ-2333-Aarv-252-IT_S17_L002).
