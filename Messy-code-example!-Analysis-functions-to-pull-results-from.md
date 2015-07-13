####Genotype data

# GLOBAL
##Chi2,D,Fst,F'st,Gst,G'st,G''st + p.val
###?? reps? p.val?
ovl <- overallTest(msats, nrep = 5,
                   stat.list = statList("chi2"), quietly = TRUE)

# SUMMARIES PER POPULATION
##allele,freq,prop x popn
alleleFreqs(msats, by.strata = TRUE)
##no.alleles, allelic.richness,obs.He,exp.He.theta,unique.alleles x locus x popn
smry <- summarizeLoci(msats, by.strata = TRUE)
smry
##?? need to have mean/sum values across loci per population aswell for no.alleles, allelic.richness,obs.He,exp.He.theta,unique.alleles

#PAIRWISE
## Chi2, D, Fst, F'st, Gst, G'st, G''st + p.val
pws <- pairwiseTest(msats, nrep = 5,
                    stat.list = list(statGst), quietly = TRUE)

pws[1]$result

sharedAlleles(msats)

####Haplotype data

#GLOBAL
##Chi2, Fst, PHist + p.val
ovl <- overallTest(dloop, nrep = 5,
                   stat.list = statList("chi2"), quietly = TRUE)

#SUMMARIES PER POPULATION
## use mean.pct to represent Nei's Da
nucDiv<-nucleotideDivergence(dloop) 
nucDiv[[1]]$within #see also nucDiv between

#Fu's F
FusFs(dloop.broad)#not working, too few seqs?

#Tajima's D
tajimasD(dloop)#not working, too few seqs?

#num. alleles, pct.unique.alleles, Heterozygosity
smry <- summary(dloop.broad, by.strata = TRUE)
smry

#PAIRWISE
##Da and mean.pct
nucDiv<-nucleotideDivergence(dloop)
nucDiv[[1]]$between #see also nucDiv within

##Chi2, Fst and PHIst
pws <- pairwiseTest(dloop, nrep = 5,
                    stat.list = list(statGst), quietly = TRUE)
pws[1]$result

##or should we be using this Da
neiDa(dloop)

