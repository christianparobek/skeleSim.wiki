3. Do we want to ask for the number of replicates (for overallTest and others) in the skeleSim object to put in the analysis_funcs function?

4. overallTest seems to repeat Fst instead of having PHIst. Shouldn't the last stat be PHIst?     
In our `overall_stats()` function I added a `complete.cases()` for the values to get down to just Chi2, Fst, and PHIst to not leave everything in. Good?      
             
   i.  For multidna objects under global summaries do we mean "genes" when it says Loci and under genind global we should have `n(genes) * (n(Loci) + 1)`? Or am I thinking of genes and loci wrong?        
            
   ii. Run overall_stats across both genes?     
   
   iii. For a genind object trying to do `overall_stats()` that calls `overallTest()` gives me the error `in .local(x, i, j, ..., drop = drop) : no loci selected `   
     
    
What's going on?   
         
    params<- new("skeleSim.params")
    params@analyses.requested<-c(Global=TRUE,Locus=TRUE,Pairwise=TRUE)
    data(nancycats)
    params@rep.result <- nancycats
    curr_scn<-1
    curr_rep<-1
    num_loci <- nLoc(nancycats)
    num_reps <- 5
    num_pops <- nPop(nancycats)
    results_gtype<-genind2gtypes(params@rep.result)
    r.m <- lapply(locNames(results_gtype), function (l){
    gtypes_this_loc<-results_gtype[,l,]
    overall_stats(gtypes_this_loc)
    })     
      
Maybe just need to remove the strata with NA or remove the locus with NAs? Will any input data have NAs?    
      
    

5. For the multidna sequence example from woodmouse, it's different than the rep.result example Eric created. The woodmouse multigene example doesn't have $dna.seqs. Would we have something like woodmouse entered for params@rep.result? Do we need another formatting chunk? The woodmouse example isn't a list of DNAbin objects... Would params@rep.result ever already be a gtypes object? Or would we have a list of sequences so we'd need `new("multidna", list(genes))` and use `sequence2gtypes(new("multidna"..))`? What would distinguish a list of sequences from the others?        

6. Using woodmouse to x.g example      

multigene example     


    data(woodmouse)
    genes <- list(gene1=woodmouse[,1:500], gene2=woodmouse[,501:965])
    x <- new("multidna", genes)
    x.g <- sequence2gtypes(x)
    strata(x.g) <- c("A", "B")
    inherits(x.g, "gtypes")

    params<- new("skeleSim.params")
    params@analyses.requested<-c(Global=TRUE,Locus=TRUE,Pairwise=TRUE)
    params@rep.result <- x.g
    curr_scn<-1
    curr_rep<-1
    num_loci <- nLoc(x.g)
    num_reps <- 5
    num_pops <- nStrata(x.g)    

 
Running `fusFs(results_gtype[,"gene2",])` gives me a warning about     
`"Warning: Fewer than 2 sequences have ambiguities (N's). Can't assign haplotypes. NULL returned.     
Error in array(x, c(length(x), 1L), if (!is.null(names(x))) list(names(x),  :     
  'data' must be of a vector type, was 'NULL' `   

7. I don't know what the result of per locus `summary(results_gtype)` should be. I can't get a result from `$locus.smry`

      

***

Answered:       
      
Using stopifnot(require(strataG, pegas)) (two lines, don't know if I can list them....)       
* Do we need to `library()` stuff within the analysis_funcs?
    a. adegenet, strataG, swfscMisc, MASS, apex: any or all of these?    
   
* How do I get to the number of genes in a gtypes object? I can get at the number of loci. I can get the number of genes through `length(loci(gtypes))`. Is there a better way?    <- just do nLoc   
        
Format data   

This is plural, "dna.seqs"
* The 'rep.result' example:
      > class(rep.result$dna.seq)      
      [1] "multidna"      
      attr(,"package")      
      [1] "apex"          

* But      
     > inherits(rep.result$dna.seq, "mulitdna")     
     [1] FALSE    
     > inherits (rep.result, "mulitdna")     
     [1] FALSE                  

rep.result is either a genind or like rep.result    
first test inherits rep.result, "genind" 
line 21 needs to be rep.result, not analysis.result
* Is `params@analysis.result$dna.seqs` always a 'multidna' object? Sometimes 'genind', correct? Do we need an if(inherits()) first?      
We convert from multidna to gtypes at lines 253-260 and convert "sim.out" from DNAbin to to gtypes at lines 262-278. Also convert genind to gtypes lines 71-73    
 1. What's "sim.out" and do we want these both much earlier? For "sim.out" we must have been referring to params@rep.result?     

* Line 67: changed   

just check genind true = multi allelic data, otherwise it's a list and we're just using the converted to gtypes
analysis.results -> rep.result

     if (class(params@analysis.results)=="multidna"){    # to:   
     if (inherits(params@analysis.results,c("multidna","gtypes")))     

but I think we've got the wrong slot in here. Or maybe not, I'm not sure...    

Don't worry, rep.result will not come out as multidna
Using the woodmouse example:

     data(woodmouse)
     genes <- list(gene1=woodmouse[,1:500], gene2=woodmouse[,501:965])
     x <- new("multidna", genes)
     x.g <- sequence2gtypes(x)
     strata(x.g) <- c("A", "B")

    # to test analysis_funcs
    params@rep.sample <- x.g
    
     class(x.g)
     [1] "gtypes"
     attr(,"package")
     [1] "strataG"
     inherits(x.g,"genind")
     [1] FALSE
     inherits(x.g,"DNAbin")
     [1] FALSE
     inherits(x.g,"gtypes")
     [1] TRUE
     inherits(x.g,"multidna")
     [1] FALSE

In how can we identify this data type other than gtypes? It doesn't have a x.g$dna.seqs but it only shows up as a gtypes object... 

Line 44: I don't know why we have the if statement. We should create a gtypes first thing and only swap to a 'genind' for those analyses we need when we need it, right?    


    # example to test
    class(rep.result$dna.seqs)
    rep.result$dna.seqs
    genes <- rep.result[[2]]
    #genes is a list
    class(genes)
    names(genes@dna) <- paste("gene", 1:length(genes@dna))
    id <- genes@labels
    df <- data.frame(id = id, strata = rep.result$strata, hap = id)
    class(df)

    test.g <- df2gtypes(df, 1) #, sequences = genes
    class(test.g) # multiDNA to gtypes

    class(rep.result)
    inherits(rep.result, "DNAbin")
    inherits(rep.result$dna.seq, "multidna")
    inherits(rep.result, "gtypes")
    # to test analysis_funcs
    params@rep.sample <- rep.result    

because it's dna.seqs
But then when it's assigned to the S4 class object I get this error:   
     inherits(params@analysis.results$dna.seq, "multidna")
     Error in params@analysis.results$dna.seq : 
       $ operator not defined for this S4 class