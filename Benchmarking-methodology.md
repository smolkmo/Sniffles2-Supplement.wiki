# Data sources
* [HG002 HiFi](https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/)
* [HG002 ONT](https://labs.epi2me.io/gm24385_q20_2021.10/)

# Mapping
All mapping was done with minimap2 to the human genome version GRCh37 to test for the GIAB v0.6 SV benchmark and GRCh38 was used to test the Challenging Medical Relevant Genes (CMRG). For both cases only main chromosomes were used (no Alts).
The -Y option was supplied to disable hard clipping (required by pbsv) and generate the --MD tag (required by Sniffles1) and the PacBio / ONT presets were used respectively. Resulting alignments were converted to BAM format, sorted and indexed using samtools 
```bash
minimap2 -ax map-ont hg002_ont.fastq -t 16 -Y --MD --reference hg_grch37_noAlts.fasta | samtools sort - > hg002_ont_grch37.bam
minimap2 -ax map-ont hg002_ont.fastq -t 16 -Y --MD --reference hg_grch38_noAlts.fasta | samtools sort - > hg002_ont_grch38.bam

minimap2 -ax map-hifi hg002_hifi.fastq -t 16 -Y --MD --reference hg_grch37_noAlts.fasta | samtools sort - > hg002_hifi_grch37.bam
minimap2 -ax map-hifi hg002_hifi.fastq -t 16 -Y --MD --reference hg_grch38_noAlts.fasta | samtools sort - > hg002_hifi_grch38.bam

samtools index hg002_ont_grch37.bam
samtools index hg002_ont_grch38.bam

samtools index hg002_hifi_grch37.bam
samtools index hg002_hifi_grch38.bam

```

# SV calling
We perform SV calling with Sniffles2, Sniffles1, pbsv, SVIM and cuteSV using default and 


# Benchmark