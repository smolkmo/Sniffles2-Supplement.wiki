We called all samples following the instructions of the [Sniffles2 population SV calling](https://github.com/fritzsedlazeck/Sniffles/wiki/SV-calling-with-Sniffles#population-sv-calling) wiki page and subsequently merged them.

Next, we used the fully-genotyped population VCF file of the rest of the analysis. We filtered out SV if they were in either of the following categories:
* SV < 10kb
* SV in either a mother or father
* SV in an the X chromsome

We ended up with SV that were only present in the probands and that were likely causative of the observed phenotype