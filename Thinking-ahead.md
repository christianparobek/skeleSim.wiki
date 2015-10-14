November 4th - Sean will write    
Wednesday, November 18th - Hangout 2pm EST     
November 27th - All review and edit Sean's 'draft'      

Some 'unfinished business' from our NIMBioS meeting:

## Thingys to implement
1. Offer the use the ability to save the simulations as genind/multiDNA objects
2. Offer analysis options: Locus and population summaries, Global summaries, Pairwise summaries
3. Pairwise analysis for multiDNA objects in StrataG.devel
4. Method to collect data midway through a simulation
5. Method to determine nrep (ex pairwiseTest...)
6. Use different mutation models
7. Examples to go along with paper or just with vignette, real data? Vignette ready to go with publication?    
       a. Documentation for functions is behind shiny, will need vignettes more than a typical manual. CRAN ready will need documentation for everything.        
       b. Rmd for starts of vignettes       
8. Vignettes (Libby and Sean - need to split duties) will start filling them out.   
       a. start a wiki for ideas, lit.     
       b. pick examples to follow through vignette 



## Potential extensions to the current skeleSim structure
7. Offer different mutation models to the user for the calculation of Nei's dA and PHIst; mutation models for microsatellite data (important for p-value for mratio); mutation rates for SNP data?
8. Offer options for number of permutations for different analyses: 0, 100, 1000
9. Saving landscape object in RmetaSim
10. Offer linkage disequilibrium as an analysis
11. Offer different ways of estmating Ne. Look to multiNe package development, in particular: LDNe, HeNe, TemporalNe
12. Enable the ability to take temporal samples from the simulations
13. Introduce genotyping and sequencing error
14. Enable the analysis of empirical user-contributed data alongside simulated data
15. Allow the user to specify starting conditions for the simulations, such as the distribution on genotypes
16. Development of a Shiny app to help users investigate and display results

## Notes
17. Analysis functions will likely need to be tweaked as relevant packages are updated, see specifics [here](https://github.com/christianparobek/skeleSim/wiki/Development-of-analysis-functions)