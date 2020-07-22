# Two Individuals

In the paper by Sigeman et al. (2020) the reference genome used is assembled from the homogametic individual which is then used in the pipeline. This introduce reference bias, the reference individual will map better to the reference genome which will introduce noise which can be seen in Figure 1. In the original pipeline this was solved by creating a consensus genome:

`vcftools --vcf {input.vcf} --non-ref-ac 2 --min-alleles 2 --max-alleles 2 --remove-filtered-all --recode --stdout > {output.vcf}
bgzip -c {output.vcf} > {output.gz}
tabix -p vcf {output.gz}
cat {input.ref} | bcftools consensus {output.gz} > {output.ref}`

Using this consensus genome gives a cleaner result as seen in Figure 2. But this method only worked with two individuals. By changing `--non-ref-ac 2` to `--non-ref-af 0.5` this method can be used for more than two individuals. Ac stands for allele count and af for allele frequency. Comparing Figure 2 and Figure 3, we can see that these two methods of constructing a consensus genome works the same in regards to the noise in Figure 1.

![AlaArvQL](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArvQL.circlize.png)
Figure 1.

![AlaArvQL.nonRefAc](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArvQL.nonRefAc.circlize.png)
Figure 2.

![AlaArvQL.nonRefAf](https://github.com/Bella2347/snakemake-sex-chr/blob/master/figures/AlaArvQL.nonRefAf.circlize.png)
Figure 3.

# Reference
Sigeman, H., Ponnikas, S. & Hansson, B. Whole-genome analysis across 10 songbird families within Sylvioidea reveals a novel autosome-sex chromosome fusion. Biol. Lett. 16, 20200082 (2020).