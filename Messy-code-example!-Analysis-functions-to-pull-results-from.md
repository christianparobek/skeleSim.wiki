     library("strataG.devel") #development version from GitHub
     library("adegenet") #2.0
     library("pegas")
     library("hierfstat") #development version from GitHub

#GENIND

##LOCUS
#####_each calculated per locus and per population x locus_
####_Target stats: num.samples, num.alleles, allelic.richness, obs.He, exp.He, theta, percent.unique.alleles_ 
     smryLoci <- summarizeLoci(msats) 
     smryPop <- summarizeLoci(msats, by.strata = TRUE)           
####_Target stats: HWE.df, HWE.p.val_
     #using genind object
     hw.test(msats)
####_Target stats: num.private.alleles_
     alleleFreqs <- alleleFreqs(msats, by.strata = TRUE)
     by.loc <- sapply(alleleFreqs, function(loc) {
     mat <- loc[, "freq", ]
     rowSums(apply(mat, 1, function(r) {
     result <- rep(FALSE, length(r))
     if(sum(r > 0) == 1) result[r > 0] <- TRUE
     result
     }))
     })
     rownames(by.loc) <- strataNames(msats)
     perLocus <- colSums(by.loc) #this has the number of alleles that are private per locus
     t(by.loc) #the rows will be have the private alleles for each population by locus
####_Target stats: mratio_
     #Sean's code using genind object
####_Target stats: mratio.p.val_
     #To implement
####_Target stats: allelic.diversity_
     nancycats.g <- genind2gtypes(nancycats) #data as gtypes
     loci <- nancycats.g@loci
     n <- ncol(loci)
     i <- loci[,1:n]
     by.loc <- sapply(i, function(x) {
     diversity(x)
     })
####_Target stats: FIS, FIT, FST_
     #convert from genind to loci, which is used by pegas
     nancycatsloci<-genind2loci(nancycats)
     #for loci
     FSTloci<-Fst(nancycatsloci)
     Fisloci <- FSTloci[ , c("Fis")]
     Fitloci <- FSTloci[ , c("Fit")]
     Fstloci <- FSTloci[ , c("Fst")]
     #for pops
     FSTpop<-Fst(nancycatsloci, pop = #column with pop information#)
     Fispop <- FSTpop[ , c("Fis")]
     Fitpop <- FSTpop[ , c("Fit")]
     Fstpop <- FSTpop[ , c("Fst")]
####_Target stats: Ne_
     #To implement

##GLOBAL
####_Target stats: Chi2.p.val; and D,Fst,F'st,Gst,G'st,G"st + p.vals_
     ovl <- overallTest(msats, nrep = 5, stat.list = statList("chi2"), quietly = TRUE)     

##PAIRWISE
####_Target stats: Chi2.p.val, D, Fst, F'st, Gst, G'st, G"st + p.vals_
     pws <- pairwiseTest(msats, nrep = 5,stat.list = list(statGst), quietly = TRUE)
     pws[1]$result
####_Target stats: shared.alleles.locus_
#####_calculated per locus and per population pair_
     sharedAlleles(msats)
####_Target stats: Chord.dist_
     # convert genind to hierfstat loci format... 
     nancycatshier <- hierfstat:::.genind2hierfstat(nancycats) #genind2hierfstat is a hidden function in hierfstat
     chord.dist <- genet.dist(nancycatshier,diploid=TRUE,method="Dch")

#MULTIDNA

##LOCUS
#####_each calculated per locus and per population x locus_
####_Target stats: nucleotide.diversity_
     nucleotideDiversity(g)
####_Target stats: Fu.F, Fu.F.p.val_
     FusFs(g)
####_Target stats: Taj.D, Taj.D.p.val_
     tajimasD(g)
####_Target stats: num.samples, num.haps, hap.richness, pct.unique.haps, Heterozygosity_
     smryLoci <- summary(g)
     smryPop <- summary(g, by.strata = TRUE)
####_Target stats: nucleotide.divergence, mean.pct.within_
     dA<-nucleotideDivergence(dloop)
     dA[[1]]$within
####_Target stats: num.private.haps_
     hapFreqs <- alleleFreqs(dloop.g, by.strata = TRUE)
     by.loc <- sapply(hapFreqs, function(loc) {
     mat <- loc[, "freq", ]
     rowSums(apply(mat, 1, function(r) {
     result <- rep(FALSE, length(r))
     if(sum(r > 0) == 1) result[r > 0] <- TRUE
     result
     }))
     })
     rownames(by.loc) <- strataNames(dloop.g)
     perLocus <- colSums(by.loc)#this has the number of haplotypes that are private per locus
     t(by.loc)# the rows will be have the private haplotypes for each population by locus
####_Target stats: Ne_
     #To implement

##GLOBAL
####_Target stats: Chi2.p.val; and Fst, PHist + p.vals_
     ovl <- overallTest(g, nrep = 5,stat.list = statList("chi2"), quietly = TRUE)

##PAIRWISE
####_Target stats: dA, mean.pct.between_
     dA<-nucleotideDivergence(dloop)
     dA[[1]]$between
####_Target stats: Chi2.p.val; and Fst, PHist + p.vals_
     pws <- pairwiseTest(g, nrep = 5, stat.list = list(statGst), quietly = TRUE)
     pws[1]$result
####_Target stats: shared.haps.locus_
     sharedAlleles(g)