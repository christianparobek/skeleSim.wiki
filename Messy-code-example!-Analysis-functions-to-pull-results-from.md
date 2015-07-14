#Genotype data

##GLOBAL
####_Target stats: Chi2,D,Fst,F'st,Gst,G'st,G"st + p-values_
ovl <- overallTest(msats, nrep = 5, stat.list = statList("chi2"), quietly = TRUE)     

##POPULATION
####_Target stats: allelic.richness, obs.He, exp.He, theta, unique.alleles_
smry <- summarizeLoci(msats, by.strata = TRUE)        

##LOCUS
####_Target stats: no.alleles_
smry <- summarizeLoci(msats)        
####_Target stats: Hardy-Weinberg test chi^2, df, Pr(chi^2 >) per locus_
library(pegas) _Using genind object_

hw.test(msats)

##PAIRWISE
####_Target stats: Chi2, D, Fst, F'st, Gst, G'st, G"st + p-values_
pws <- pairwiseTest(msats, nrep = 5,stat.list = list(statGst), quietly = TRUE)

pws[1]$result
####_Target stats: shared alleles_
sharedAlleles(msats)


#Haplotype data

##GLOBAL
####_Target stats: Chi2, Fst, PHist + p-values_
ovl <- overallTest(g, nrep = 5,stat.list = statList("chi2"), quietly = TRUE)

##POPULATION
####_Target stats: nucleotide.diversity_
nucleotideDiversity(g)
####_Target stats: Fu's F_
FusFs(g)
####_Target stats: Tajima's D_
tajimasD(g)
####_Target stats: num. alleles, pct.unique.alleles, Heterozygosity_
smry <- summary(g, by.strata = TRUE)
####_Target stats: nucleotide.divergence, Nei's dA mean.pct_
dA<-nucleotideDivergence(dloop)

dA[[1]]$within

##LOCUS
####_Target stats: nucleotide.diversity_
nucleotideDiversity(g)
####_Target stats: num. haplotypes, Heterozygosity_
smry <- summary(g)

##PAIRWISE
####_Target stats: nucleotide.divergence, Nei's dA mean.pct_
dA<-nucleotideDivergence(dloop)

dA[[1]]$between
####_Target stats: Chi2, Fst and PHIst_
pws <- pairwiseTest(g, nrep = 5, stat.list = list(statGst), quietly = TRUE)

pws[1]$result
####_Target stats: shared.haplotypes(alleles)_
sharedAlleles(g)