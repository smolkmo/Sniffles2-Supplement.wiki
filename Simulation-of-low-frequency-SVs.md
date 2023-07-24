# Data sources
* [HG002 reads](https://labs.epi2me.io/gm24385_q20_2021.10/)
* [HG002 variants](https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/NIST_SV_v0.6/)
* [HG00733 reads](https://www.internationalgenome.org/data-portal/search?q=HG00733)
* [HG00733 variants](https://ftp.hgsc.bcm.edu/Software/Truvari/3.1/sample_vcfs/hg19/li/HG00733.vcf.gz)

# Simulating low-frequency SV
We used `samtools view --subsample` to create subset of reads fo `HG002` and `HG00733` at the following concentrations:
| HG002 coverage | HG002 proportion | HG00733 coverage | HG00733 proportion |
| -- | -- | -- | -- |
|  5 |  7% | 63 | 93% |
|  7 | 10% | 63 | 90% |
| 10 | 14% | 60 | 86% |
| 15 | 21% | 55 | 79% |
| 20 | 28% | 50 | 72% |

# Analysis

## Mapping
Mapping was performed following the steps of the benchmark

## SV calling
```bash
# Sniffles2 mosaic
sniffles2 --tandem-repeats human_hs37d5.trf.bed -i hg002_hg00733.bam -t 8 --reference grch37.fasta -v sniffles2_hg002_hg00733_mosaic.vcf --mosaic
# Sniffles2 germline (default)
sniffles2 --tandem-repeats human_hs37d5.trf.bed -i hg002_hg00733.bam -t 8 --reference grch37.fasta -v sniffles2_hg002_hg00733_germline.vcf
# cuteSV
cuteSV --max_cluster_bias_INS 100 --diff_ratio_merging_INS 0.3 --max_cluster_bias_DEL 100 --diff_ratio_merging_DEL 0.3 --genotype -t 8 hg002_hg00733.bam  grch37.fasta  cute_SV_hg002_hg00733.vcf tmp
```

## SV benchmark
We then used the SV from the GIAB v0.6 benchmark (see [benchmark](https://github.com/smolkmo/Sniffles2-Supplement/wiki/Benchmarking-methodology)) and compared the three call sets: Sniffles germline, Sniffles mosaic and cuteSV. For Sniffles mosaic we also filtered GIAB v0.6 benchmark based on the variant allele frequency (VAF) range that Sniffles2 mosaic mode uses (VAF 5%-20%) to compute the adjusted recall.