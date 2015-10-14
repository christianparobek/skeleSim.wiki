Some 'unfinished business' from our NIMBioS meeting:

## Thingys to implement
* Offer the use the ability to save the simulations as genind/multiDNA objects
* Offer analysis options: Locus and population summaries, Global summaries, Pairwise summaries
* Pairwise analysis for multiDNA objects in StrataG.devel
* Method to collect data midway through a simulation
* Method to determine nrep (ex pairwiseTest...)
* Use different mutation models


## Potential extensions to the current skeleSim structure
* Offer different mutation models to the user for the calculation of Nei's dA and PHIst; mutation models for microsatellite data (important for p-value for mratio); mutation rates for SNP data?
* Offer options for number of permutations for different analyses: 0, 100, 1000
* Saving landscape object in RmetaSim
* Offer linkage disequilibrium as an analysis
* Offer different ways of estmating Ne. Look to multiNe package development, in particular: LDNe, HeNe, TemporalNe
* Enable the ability to take temporal samples from the simulations
* Introduce genotyping and sequencing error
* Enable the analysis of empirical user-contributed data alongside simulated data
* Allow the user to specify starting conditions for the simulations, such as the distribution on genotypes
* Development of a Shiny app to help users investigate and display results

## Notes
* Analysis functions will likely need to be tweaked as relevant packages are updated, see specifics [here](https://github.com/christianparobek/skeleSim/wiki/Development-of-analysis-functions)