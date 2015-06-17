The SkeleSim user will likely have a question, or use of the simulated data in mind, that will require certain summary statistics to be calculated from the simulated data. Here are the ones we envisage providing:

###Haploid sequence data
**Population specific**
* localFST - Beta of Weir and Hill 2002 NOT of Foll and Gaggiotti 2006
* HapFreq <- haplotype frequencies of each population
* HapDiv <- haplotype diversities of each population
* EffHap <- Effective number of haplotypes
* NucDiv <- nucleotide diversity by locus
* UHap <- percent unique haplotypes
* TajD <- Tajima’s D _- not sure about including this_
* Ne <- effective population size

**Population pair-wise**
* NeiD <- Nei's Da for each pair of populations
* FST <- Nei's pairwise FST
* GST <- Nei's pairwise GST
* DJost <- This function calculates Jost's D
* GprimeST <- This function calculates Hedrick's G'st
* PhiST <- pairwise phiST, Excoffier et al. 1992

**Global statistics**
* AMOVA <- analysis of molecular variance
* globalFST


###Microsatellite/SNP data

**Population specific**
* localFST <- Beta of Weir and Hill 2002 NOT of Foll and Gaggiotti 2006
* HWE <- test for Hardy-Weinberg equilibrium
* AlFreqs <- compute scaled allele frequencies
* AlRich <- rarefied allele counts, produces a table of rows (loci) and columns (pops), min.all is the number of alleles used for rarefaction
* He <- Heterozygosity
* Fis <- inbreeding coefficient
* GWstat <- Garza Williamson statistic
* Ne <- effective population size

**Population pair-wise**
* DJost <- This function calculates Jost's D
* GprimeST <- This function calculates Hedrick's G'st
* GST <- This function calculates Nei's Gst
* FST <- pairwise FST

**Global statistics**
* AMOVA <- analysis of molecular variance
* globalFST 
