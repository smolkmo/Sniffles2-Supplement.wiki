# Data sources
* [HG002 HiFi](https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/)
* [HG002 ONT](https://labs.epi2me.io/gm24385_q20_2021.10/)
* [HG002 GIAB 0.6](https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/NIST_SV_v0.6/)
* [HG002 GIAB CMRG](https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/CMRG_v1.00/)

# Mapping
All mapping was done with minimap2 to the human genome version GRCh37 to test for the GIAB v0.6 SV benchmark and GRCh38 was used to test the Challenging Medical Relevant Genes (CMRG). For both cases only main chromosomes were used (no Alts).
The -Y option was supplied to disable hard clipping (required by pbsv) and generate the --MD tag (required by Sniffles1) and the PacBio / ONT presets were used respectively. Resulting alignments were converted to BAM format, sorted and indexed using samtools 
```bash
for genome in "grch37" "grch38"; do
    # ONT
    minimap2 -ax map-ont hg002_ont.fastq -t 16 -Y --MD --reference hg_${genome}_noAlts.fasta | samtools sort - > hg002_ont_${genome}.bam
    samtools index hg002_ont_${genome}.bam
    # HiFi
    minimap2 -ax map-hifi hg002_hifi.fastq -t 16 -Y --MD --reference hg_${genome}_noAlts.fasta | samtools sort - > hg002_hifi_${genome}.bam
    samtools index hg002_hifi_${genome}.bam
done
```

# SV calling
We perform SV calling with Sniffles2, Sniffles1, pbsv, SVIM and cuteSV using default and sensitive parameters

## Default parameters
### ONT
```bash
for genome in "grch37" "grch38"; do
    # Sniffles2
    sniffles2 --tandem-repeats human_hs37d5.trf.bed -i hg002_ont_${genome}.bam -v sniffles2_hg002_ont_${genome}.vcf -t 8 --reference ${genome}.fasta
    # Sniffles1
    sniffles1 -m hg002_ont_${genome}.bam -v sniffles1_hg002_ont_${genome}.vcf -t 8
    # cuteSV
    cuteSV --max_cluster_bias_INS 100 --diff_ratio_merging_INS 0.3 --max_cluster_bias_DEL 100 --diff_ratio_merging_DEL 0.3 --genotype -t 8 hg002_ont_${genome}.bam ${genome}.fasta cutesv_hg002_ont_${genome}.vcf tmp
    # pbsv
    bash -c "pbsv discover -s hg2 --tandem-repeats human_hs37d5.trf.bed hg002_ont_${genome}.bam pbsv.svsig.gz && pbsv call -j 8 ${genome}.fasta pbsv.svsig.gz pbsv_hg002_ont_${genome}.vcf" 
    # SVIM
    svim alignment --sequence_alleles tmp hg002_ont_${genome}.bam ${genome}.fasta && mv variants.vcf svim_hg002_ont_${genome}.vcf
done
```

### HiFi
```bash
for genome in "grch37" "grch38"; do
    # Sniffles2
    sniffles2  --tandem-repeats human_hs37d5.trf.bed -i hg002_hifi_${genome}.bam -v sniffles2_hg002_hifi_${genome}.vcf -t 8 --reference ${genome}.fasta
    # Sniffles1
    sniffles1  -m hg002_hifi_${genome}.bam -v sniffles1_hg002_hifi_${genome}.vcf -t 8
    # cuteSV
    cuteSV --max_cluster_bias_INS 1000 --diff_ratio_merging_INS 0.9 --max_cluster_bias_DEL 1000 --diff_ratio_merging_DEL 0.5  --genotype -t 8 hg002_hifi_${genome}.bam ${genome}.fasta cutesv_hg002_hifi_${genome}.vcf tmp
    # pbsv
    bash -c "pbsv discover -s hg2 --tandem-repeats human_hs37d5.trf.bed hg002_hifi_${genome}.bam pbsv.svsig.gz && pbsv call -j 8 --ccs  ${genome}.fasta pbsv.svsig.gz pbsv_hg002_hifi_${genome}.vcf" 
    # SVIM
    svim alignment --sequence_alleles tmp hg002_hifi_${genome}.bam ${genome}.fasta && mv variants.vcf svim_hg002_hifi_${genome}.vcf
done
```

## Sensitive parameters
### ONT
```bash
for genome in "grch37" "grch38"; do
    # Sniffles2
    sniffles2 --minsupport 2 --tandem-repeats human_hs37d5.trf.bed -i hg002_ont_${genome}.bam -v sniffles2_hg002_ont_${genome}.vcf -t 8 --reference ${genome}.fasta
    # Sniffles1
    sniffles1 -s 2 -m hg002_ont_${genome}.bam -v sniffles1_hg002_ont_${genome}.vcf -t 8
    # cuteSV
    cuteSV --max_cluster_bias_INS 100 --diff_ratio_merging_INS 0.3 --max_cluster_bias_DEL 100 --diff_ratio_merging_DEL 0.3 -s 2 --genotype -t 8 hg002_ont_${genome}.bam ${genome}.fasta cutesv_hg002_ont_${genome}.vcf tmp
    # pbsv
    bash -c "pbsv discover -s hg2 --tandem-repeats human_hs37d5.trf.bed hg002_ont_${genome}.bam pbsv.svsig.gz && pbsv call -j 8  -A 2 ${genome}.fasta pbsv.svsig.gz pbsv_hg002_ont_${genome}.vcf" 
    # SVIM
    svim alignment --sequence_alleles tmp hg002_ont_${genome}.bam ${genome}.fasta && mv variants.vcf svim_hg002_ont_${genome}.vcf
done
```

### HiFi
```bash
for genome in "grch37" "grch38"; do
    # Sniffles1
    sniffles1 -s 2 -m hg002_hifi_${genome}.bam -v sniffles1_hg002_hifi_${genome}.vcf -t 8
    # cuteSV
    cuteSV --max_cluster_bias_INS 1000 --diff_ratio_merging_INS 0.9 --max_cluster_bias_DEL 1000 --diff_ratio_merging_DEL 0.5 -s 2 --genotype -t 8 hg002_hifi_${genome}.bam ${genome}.fasta cutesv_hg002_hifi_${genome}.vcf tmp
    # pbsv
    bash -c "pbsv discover -s hg2 --tandem-repeats human_hs37d5.trf.bed hg002_hifi_${genome}.bam pbsv.svsig.gz && pbsv call -j 8 --ccs -A 2 ${genome}.fasta pbsv.svsig.gz pbsv_hg002_hifi_${genome}.vcf" 
    # SVIM
    svim alignment --sequence_alleles tmp hg002_hifi_${genome}.bam ${genome}.fasta && mv variants.vcf _hg002_hifi_${genome}.vcf
done
```

# Benchmark
## GRCh37 / GIAB v0.6 SV benchmark
```bash
for longreads in "ont" "hifi"; do
    truvari bench -b HG002_SVs_Tier1_v0.6.vcf.gz -c hg002_${longreads}_grch37.vcf -o truvari_bench_${longreads} -f grch37.fasta --includebed HG002_SVs_Tier1_v0.6.bed --passonly --giabreport
done
```

## GRCh38 / Challenging Medical Relevant Genes (CMRG) benchmark
```bash
for longreads in "ont" "hifi"; do
    truvari bench -b HG002_CMRG_v0.01.vcf.gz -c hg002_${longreads}_grch38.vcf -o truvari_bench -f grch38.fa --includebed HG002_GRCh38_CRMG_v0.01.bed --passonly
done
```

