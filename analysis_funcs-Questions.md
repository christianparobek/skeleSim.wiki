1. Format data   

* The 'rep.result' example:
      > class(rep.result$dna.seq)      
      [1] "multidna"      
      attr(,"package")      
      [1] "apex"          

* But      
     > inherits(rep.result$dna.seq, "mulitdna")     
     [1] FALSE    
     > inherits            

* Is params@analysis.result$dna.seq always a 'multidna' object? Do we need an if(inherits()) first?    
We convert from multidna to gtypes at lines 253-260 and convert "sim.out" from DNAbin to to gtypes at lines 262-278.    
1. What's "sim.out" and do we want these both much earlier? For "sim.out" we must have been referring to params@rep.result

