# Data sources
* [HG002 ONT son](https://labs.epi2me.io/gm24385_q20_2021.10/)
* [HG003 ONT father](https://ftp.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/AshkenazimTrio/HG003_NA24149_father/)
* [HG004 ONT mother](https://ftp.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/AshkenazimTrio/HG004_NA24143_mother/)

# Mapping
All mapping was done with minimap2 to the human genome version GRCh37 using only main chromosomes were used (no Alts).
Resulting alignments were converted to BAM format, sorted and indexed using samtools 
```bash
for sample_id in "hg002" "hg003" "hg004"; do
    minimap2 -ax map-ont ${sample_id}_ont.fastq -t 16 --reference hg_grch37_noAlts.fasta | samtools sort - > ${sample_id}_ont_grch37.bam
    samtools inde ${sample_id}_ont_grch37.bam
done
```

# SV calling
We perform germline SV calling with Sniffles2 using default parameters and cuteSV sensitive parameters:
## Sniffles2
### Calling
```bash
for sample_id in "hg002" "hg003" "hg004"; do
    sniffles2 --tandem-repeats human_hs37d5.trf.bed --input ${sample_id}_grch37.bam --vcf sniffles2_${sample_id}_grch37.vcf.gz --snf sniffles2_${sample_id}_grch37.snf --threads 8 --reference grch37.fasta
done
```
### Population merge
We perform population merge using the `.snf` output files from Sniffles2:
```bash
sniffles2 --input hg002_grch37.snf hg003_grch37.snf hg004_grch37.snf --threads 8 --reference grch37.fasta --vcf sniffles2_trio_grch37.vcf.gz
```

## cuteSV
### Calling
```bash
for sample_id in "hg002" "hg003" "hg004"; do
    cuteSV --max_cluster_bias_INS 100 --diff_ratio_merging_INS 0.3 --max_cluster_bias_DEL 100 --diff_ratio_merging_DEL 0.3 -s 2 --genotype -t 8 ${sample_id}_grch37.bam grch37.fasta cutesv_${sample_id}_grch37.vcf tmp
done
```
### SURVIVOR merge
```bash
ls cutesv_hg002_grch37.vcf cutesv_hg003_grch37.vcf cutesv_hg004_grch37.vcf > trio_samples.list
survivor merge trio_samples.list 1000 1 1 0 0 50 cuteSV_trio_grch37.vcf
```
### cuteSV force-genotype and SURVIVOR merge
```bash
# Calling
for sample_id in "hg002" "hg003" "hg004"; do
    cuteSV --max_cluster_bias_INS 100 --diff_ratio_merging_INS 0.3 --max_cluster_bias_DEL 100 --diff_ratio_merging_DEL 0.3 -s 2 --genotype -t 8 ${sample_id}_grch37.bam grch37.fasta cutesv_${sample_id}_grch37_force.vcf tmp -Ivcf cuteSV_trio_grch37.vcf
done
# Merge
ls cutesv_hg002_grch37_force.vcf cutesv_hg003_grch37_force.vcf cutesv_hg004_grch37_force.vcf > trio_samples_force.list
survivor merge trio_samples_force.list 1000 1 1 0 0 50 cuteSV_trio_grch37_force.vcf
```

# Mendelian consistency test
We performed a Mendelian consistency test using `bcftools`'s Mendelian plugin with the three output files: Sniffles2 population merge, cuteSV and cuteSV force-called
```bash
# Sniffles2 population
bcftools +mendelian sniffles2_trio_grch37.vcf.gz -t hg004,hg003,hg002
# cuteSV vanilla
bcftools +mendelian cuteSV_trio_grch37.vcf -t hg004,hg003,hg002
# cuteSV force-called
bcftools +mendelian cuteSV_trio_grch37_force.vcf -t hg004,hg003,hg002
```
