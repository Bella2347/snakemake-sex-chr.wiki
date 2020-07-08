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
The allele frequency is also calculated separatly for each sex and is then filtered to only keep sites that have an allele frequency between 0.4 and 0.6 (not optimized range) using the python script [filterAllFreq.py](https://github.com/Bella2347/snakemake-sex-chr/blob/master/code/filterAllFreq.py). In [this document](https://github.com/Bella2347/snakemake-sex-chr/blob/master/all_freq.sh) one can see which commands are used to calculate the allele frequency used. The calculations are similar to those used for singletons.


# Proportion of heterozygosity at each site
The proportion of heterozygosity is calculated in a similar way to allele frequency and singletons. The proportion of heterozygot individual for each sex is calculated with a python script, [cal_heteroHomoRatio.py](https://github.com/Bella2347/snakemake-sex-chr/blob/master/code/cal_heteroHomoRatio.py), from a VCF-file. In [this document](https://github.com/Bella2347/snakemake-sex-chr/blob/master/cal_ratio.sh) the commands used can be seen. First the VCF-file from the pipeline is filtered. The filering of the VCF-file is also done in the other methods but the results are not saved to a new VCF-file. Regardless of which method is used, I will modify the pipeline to produce a filtered VCF-file.

As for singletons and the allele frequency, sites which meet for either of the sexes is saved and the number of sites in a window is then counted. I tested three (but in practis it was only two) different criteria, that at least 0.5 of individuals should be heterozygot, 0.8 och 0.9. When run with only one individual of each sex, you get that either all are heterozygot or none. For three individuals of each sex you can have 0, 0.33, 0.66 or 1 heterozygsity. I plotted therefore both the limit 0.5 and 0.8 for the multiple individual run, but only 0.5 for the other. 


# Comparing the different methods

![2sampAlt2singletons](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArv.singletons.hetSites.allFreq.allDiv.circlize.png)
Figure 1. Here are the four different approaches shown using two skylark samples (female: QL-1681-19_S46_L006, male: QL-1681-21_S47_L006). All approaches works well in this case.

![multipleSamplesAlt2Singletons](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArv.hetSites0508.allFreq.allDiv.circlize.png)
Figure 2. Three approaches on six skylark samples (SJ-2333-Aarv-043-NL_S13_L001, SJ-2333-Aarv-052-NL_S3_L001, SJ-2333-Aarv-313-NL_S14_L001, SJ-2333-Aarv-249-IT_S21_L002, SJ-2333-Aarv-252-IT_S23_L002, SJ-2333-Aarv-252-IT_S17_L002).

In Figure 2 we can see that the allele divergence misses the signal on chromosome 3. The allele frequency and proportion of heterozygosity (0.5) both look good but for the heterozygosity (0.8) no signal is found. 


# Comparing different statistics
When calculating the allele divergence you get one value per sex for each window, similar to how the genome coverage is given. From this, the ratio and scaled ratio is calculated. For singletons, allele frequency and heterozygosity one gets a list of sites. The number of sites in a window is then calculated and the ratio, scaled ratio, difference and scaled difference is then calculated. I plotted the scaled ratio and scaled difference for the allele frequency and heterozygosity to see which statistic is the best. For Figure 1 and 2, the scaled difference is used.

![allFreqStatistica](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArv.allFreq.circlize.png)
Figure 3. 

![hetStatistica](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArv.hetSite05.circlize.png)
Figure 4. 

I also plotted heterozygosity 0.8, but the scaled ratio did not look better. 