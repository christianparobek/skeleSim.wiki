# ####Genotype data

## # GLOBAL
## Target stats: Chi2,D,Fst,F'st,Gst,G'st,G"st + p-values
ovl <- overallTest(msats, nrep = 5, stat.list = statList("chi2"), quietly = TRUE)

## # POPULATION
## Target stats: allele frequencies
alleleFreqs(msats, by.strata = TRUE)
## Target stats: no.alleles, allelic.richness, obs.He, exp.He, theta, unique.alleles
smry <- summarizeLoci(msats, by.strata = TRUE)

## # PAIRWISE
## Target stats: Chi2, D, Fst, F'st, Gst, G'st, G"st + p-values
pws <- pairwiseTest(msats, nrep = 5,stat.list = list(statGst), quietly = TRUE)

pws[1]$result

## Target stats: shared alleles
sharedAlleles(msats)



# ####Haplotype data

## # GLOBAL
## Target stats: Chi2, Fst, PHist + p-values
ovl <- overallTest(g, nrep = 5,stat.list = statList("chi2"), quietly = TRUE)

## # POPULATION
## Target stats: use mean.pct to represent Nei's Da
nucDiv<-nucleotideDivergence(g) 

nucDiv[[1]]$within

## Target stats: Fu's F
FusFs(g)#not working, too few seqs?

## Target stats: Tajima's D
tajimasD(g)#not working, too few seqs?

# Target stats: num. alleles, pct.unique.alleles, Heterozygosity
smry <- summary(g, by.strata = TRUE)

## # PAIRWISE
## Target stats: Nei's Da and mean.pct
nucDiv<-nucleotideDivergence(g)

nucDiv[[1]]$between

#...or

neiDa(g)

## Target stats: Chi2, Fst and PHIst
pws <- pairwiseTest(g, nrep = 5, stat.list = list(statGst), quietly = TRUE)

pws[1]$result