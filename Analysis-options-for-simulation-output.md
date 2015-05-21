The SkeleSim user will likely have a question, or use of the simulated data in mind, that will require certain summary statistics to be calculated from the simulated data. Here are the ones we envisage providing:

###Haploid sequence data
**Population specific**
* localFst - Beta of Weir and Hill 2002 NOT of Foll and Gaggiotti 2006)
* HapFreq <- haplotype frequencies of each population
* HapDiv <- haplotype diversities of each population
* NucDiv <- nucleotide diversity by site
* UHap <- percent unique haplotypes
* TajD <- Tajima’s D

**Population pair-wise**
* NeiD <- Nei's Da for each pair of populations
* Fst <- pairwise FST
* Phist <- pairwise phiST, Excoffier et al. 1992

**Global statistics**
* AMOVA <- analysis of molecular variance
* Global Fst


###Microsatellite/SNP data

**Population specific**
* localFst <- Beta of Weir and Hill 2002 NOT of Foll and Gaggiotti 2006
* HWE <- test for Hardy-Weinberg equilibrium
* AlFreqs <- compute scaled allele frequencies
* AlRich <- rarified allele counts, produces a table of rows (loci) and columns (pops), min.all is the number of alleles used for rarefaction

**Population pair-wise**
* DJost <- This function calculates Jost's D
* GprimeST <- This function calculates Hedrick's G'st
* GST <- This function calculates Nei's Gst
* FST <- pairwise FST

**Global statistics**
* AMOVA <- analysis of molecular variance
* Global Fst 
