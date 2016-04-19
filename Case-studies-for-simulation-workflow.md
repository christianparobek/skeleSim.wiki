### These are examples of null model construction using simulators, to help showcase possible uses of SkeleSim.

****Overall instructions: getting started**** 
   

     library(skeleSim)     
     skeleSimGUI()    


Skelesim involves several steps of operation.  First you will perform some basic setup tasks like setting a root directory, file naming, and choosing a simulator.  Then you will define your first scenario. Additional scenarios will be easy to add after that. Each step occurs through a GUI interface. At any time you can also see "under the hood" by looking at the skeleSim object, which has all parameters of all scenarios (and more).

The following text will walk you through two examples: 

1. forecasting outcomes
2. power analysis.


<center><h1>***Example 1 (FORECASTING):*** </h1></center>

**Objective: To create a forecast of possible outcomes for a population of interest, such as a rare species.**  Say the species has already been genotyped at its current state, and managers would like to know what will happen to the population in 50 years (1) if no management action is taken or (2) if management is taken to connect this population to another population.  You will want to compare number of alleles that exist in your population under both of these actions: no action and reconnecting populations.

Because we have a current genetic dataset for the population(s), we want to simulate forward in time (forward in time is the only way to use current genetic data to start the simulation).

The skeleSim interface has multiple tabs.  You will initially need to go through all the tabs in order to define your simulation parameters.  

**Actions tab- saving and loading.**  The first tab "Actions" is used when you are ready to run your simulations (not yet!) or if you have already run some scenarios and want to add a new, different scenario, so you want to upload an existing skeleSim object (nope, not yet). These actions will be covered later. You will want to set your 'Simulation Root Directory'. 

[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen1_Actions.png]]   

The first thing to do is to click on "Help Choosing Simulator". This tab is to help you decide whether to use a forward in time or coalescent approach.  

[image showing how you'd answer these intro questions that would answer forward-in-time]

**General Conf Tab: General parameters of skelesim.**  You already know you want a forward in time simulation, so move on to "General Conf".   
       
1. Name your project.  This should distinguish this project from any other simulation projects you are working on (such as species name, objective, etc).  We'll call this one "Connect_or_not". 
2. Choose the number of simulation rep(licates).  The more you run, the longer it takes.  For a first pass, you might run 100. For more refined estimates you might run 1 000.     
3. Choose which analyses you will run (see text explaining the Analyses).  For now, you can check each box.   
4. Set the number of permutations for significance tests.  *what now?*    
5. Lastly, name the directory in which you want to run simulations.  This directory might include already genotyped files, previously saved results, or other related files.  Notice that when you change this, and some other parameters in skeleSim, you see immediate feedback on the right part of the screen.       

[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen2_Gen_Conf.png]]   

**Scenario Conf Tab: Population/ sample size, migration, loci** Next go to the tab "Scenario Conf".  This is where most of your simulation parameters will be defined.  Note that there is a tab structure *within* this tab: "Population characteristics," "Among population migration rate" and "Locus characteristics".  We'll fill out each of these in turn.  First though we must fill out the box on the left.  This defines the very basics: number of populations, etc.

[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen3_Pop_Samp_Sizes.png]]   

Our simulation is going to be for two disconnected populations that may or may not get connected via management.   
    
1. Choose "2" for number of populations.  You can see that as you increase the number of populations, more text boxes open on the right- as you add more populations you have to define each population size.  
2. Choose your population sizes and sample sizes.  Let's make one population big (2000) and one small (100).  And we can take 20 samples from each.

Now click on "Among population migration rate".  This page allows you to set each pairwise, directional migration rate (from and to each population from each other population).  Our first scenario is going to assume no migration at all, so select "user" under the Migration Model and enter zeroes in each box.  Note that on the left there is a pull down menu which has different migration models: 2 dimensional stepping stone, etc.  (You can try each of these to see the available options and what each looks like.)  'User' means that you will manually define each cell of the matrix- the other options help fill out the cells with internal calculations.  Distance means that a user defined function of dispersal must be given- this will be explained in another vignette (ANOTHER VIGNETTE NEEDED).

[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen4_Migr_rate.png]]

Now click on "Locus Characteristics".  This page allows you to set the number of loci (on the left), type of molecular marker (on the left), and mutation rate (on the right).  For this first try we can choose "microsatellite" and leave the mutation rates as their default (1e -4).  Type in 20 for number of loci.  (Another vignette will walk you through how to analyze the power of different numbers of loci)(ANOTHER VIGNETTE NEEDED).

[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen5_Loc_Mut_rate.png]]  

**Rmetasim Params Tab: life history matrices and allele frequencies**  Now the basic parameters are set.  The next step is some particular parameters to the underlying simulation engine, either rmetasim or simcoal.  The two things you can do that are specific to rmetasim are to specify the reproduction/ mating/ survival matrices, and to specify the initial allele frequencies for the population. In this case we are especially interested to start the population with a given set of allele frequencies. Skelesim will soon allow inputting actual allele frequencies but for now we'd just like to match the number of alleles in our real dataset to the number of alleles in our simulations. Here, we might know that some of our loci (7) have 5 alleles per locus, while the rest (13) have 8 alleles per locus. You must enter these numbers into each of the boxes shown on the screen- don't forget to scroll to the right- there are 20 loci!


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen6_Metasim_pop_matrices.png]]   


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen7_Metasim_allele_freq.png]]


Now that you have defined your first scenario, you can click on the "Current ssClass" tab at the top.  This will show you 'under the hood' all the slots in this object.  You can see all the parameters that you just set by looking at "@ scenarios :List of 1".


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen8_ssClass.png]]


**First Save.**  It's now a good point to save the current object.  Just go to the "Actions" tab and click "save skelesim parameters to a file".  Just type in a filename.

Now, to define the other scenario, the one with migration.  What you want to do is keep all the parameters of the scenario the same except change the migration rate.  So go to the "Scenario Conf" tab and change the "which scenario" box to "2".  Careful not to increase it further (3,4,..) as that will create more new scenarios. Confirm that the pull down list for "Migration Model" has selected "user".  You can now specify a migration into the population of interest (within "Among population migration".  Enter a migration rate of 0.1 from population 1 to population 2.  The diagram below the migration table helps you to make sure you've made the migration going in the right direction!


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial1/screen9_Scen2_diff_migr.png]]


And that is all you have to do to create this second scenario.  The unique aspect of skeleSim is that to create a new scenario, just start with one of the existing scenarios, increase the number of scenarios by one, and adjust the parameter you want to change.

Now go back to the "Current ssClass" tab at the top and look over the parameters of each of your simulations to make sure everything is as you'd like it to be.  You should now see 2 entries that say "Formal class 'scenario.params' [package "skeleSim"] with 10 slots".  These are you two scenarios

Now you are ready to run.  Go back to the Actions tab, save your skelesim object, select the root directory you would like to run in, and click run simulation.  You can then open your skelesim object in the running R session.  Just load up the .Rdata file ("Connect_or_not.20160316.1028.1618.params.rdata" for example) and type in ssClass- this will show your object and the results.



<center><h1>***Example 2 (CHOOSING SAMPLE SIZE):*** </h1></center>

**Objective: To plan the best sampling effort in terms of number of markers or number of samples, for a planned population genetic study. ** The best sampling effort is one that ensures you detect the effect or process you are interested in.  (This is called power analysis- an introduction to this topic can be found at [this website](http://documents.software.dell.com/Statistics/Textbook/Power-Analysis)).

In a common example, we want to infer demographic change from a genetic dataset.  Specifically, we want to conclude, did a species undergo a recent population decline?  This may be detected in a variety of ways but one simple way is the M-ratio.  The M-ratio is a genetic statistic calculated as (number of occupied allelic states/ total number of possible states), and is only for microsatellites. Low values of this ratio indicate a recent bottleneck, as described in [Garza and Williamson (2001)](http://onlinelibrary.wiley.com/doi/10.1046/j.1365-294X.2001.01190.x/full).

So, we want to compare the power of different sampling strategies (different number of markers and different number of samples) to detect a bottleneck using a simple statistic (M ratio).  We want to be able to say, for example, 10 markers have a 90% chance of detecting a bottleneck of a given size.  In the end, the goal is to identify a sampling strategy that has sufficiently high power for this type of study, but not to waste sampling effort (not to sample TOO much).  As described in Hoban et al (2013 Methods in Ecol & Evol), simulations can be used to test a variety of sampling strategies. 

To use skelesim to test different sampling strategies, you will want to simulate different demographic histories (different sizes of bottlenecks) as well as different sampling strategies and number of molecular markers.  In this example, you will simulate three severities of bottleneck: from a historic size of 20 000 to 500, and from a historic size of 2 000 to 500.  You will also simulate genotyping 5, 10, or 20 microsatellites.  Each combination of ‘number of markers’ and ‘population demographic history’ is referred to as a ‘scenario.’  While this example will include six scenarios (2 times 3) for this kind of study (planning sampling strategy), you may want to simulate many more scenarios.

Skelesim will allow you to easily create genetic datasets under these conditions.  It will also summarize the datasets under each scenario with genetic statistics like the M ratio.  You can thus see what M ratio would result from these different bottlenecks, when genotyping is done with a certain number of markers.  You can calculate the mean M ratio as well as the variance, for each scenario. SkeleSim calculates the M-ratio as part of the "Locus" group of analyses for genind objects from rmetasim.

In Hoban et al (2013 Methods in Ecol & Evol), I found that, for species with different sized bottlenecks (specifically European bison and Iberian lynx), very different M-ratios would develop, and that different sampling strategies were appropriate.  In particular, weaker bottlenecks (less severe population size reductions) would require higher sampling efforts.

To get started, take a look at the interface.  You will see that the skeleSim interface has multiple tabs.  You will usually need to go through all the tabs in order to define your simulation parameters.  

**Actions tab- saving and loading.**  The first tab "Actions" is used when you are ready to run your simulations (not yet!) or if you have already run some scenarios and want to add a new, different scenario, so you want to upload an existing skeleSim object (nope, not yet).  These actions will be covered later.

The first thing to do is to click on "Intro Questions".  This tab is to help you decide whether to use a forward in time or coalescent approach.  

**General Conf Tab: General parameters of skelesim.** You already know you want a forward in time simulation, so move on to "General Conf". Under here, you name your project. This should distinguish this project from any other simulation projects you are working on (such as species name, objective, etc). We'll call this one "Power_analysis_1". Then you choose the number of simulation rep(licates). The more you run, the longer it takes. For a first pass, you might run 100. For more refined estimates you might run 1 000. Last you choose which analyses you will run (see text explaining the Analyses). For now, you can check each box. Lastly, name the directory that you want simulations to run in. This directory might include already genotyped files, previously saved results, or other related files. Notice that when you change this, and some other parameters in skeleSim, you see immediate feedback on the right part of the screen. 


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial2/screen2_GenConf.JPG]]   


*Scenario Conf Tab: Population/ sample size, migration, loci * Next go to the tab "Scenario Conf". This is where most of your simulation parameters will be defined. Note that there is a tab structure within this tab: "Population characteristics," "Among population migration rate" and "Locus characteristics". We'll fill out each of these in turn. First though we must fill out the box on the left. This defines the very basics: number of populations, etc.  In this example we will have two populations.  One of these will have gone through a bottleneck and the other not.  For now, set the population size of one population to 1000, and the other population to 10.  We will leave sample sizes at 20.

Next click on the next tab within "Scenario Conf"- "Among population migration rate"  Here, first click the "user" migration Model on the left.  Then, fill in a migration rate of 0.01 from each population to the other.


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial2/screen5_migr_rates.JPG]]  


Next, click on "Locus Characteristics".  Here, define the number of loci to "20".  We will leave all mutation rates at the default for now.  Ok, now all scenario parameters are set.  We will move on to setting simulator specific parameters, in this case for Simcoal.


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial2/screen6_loci.JPG]]  


**Simcoal Params Tab: historical events, growth rates, sample times  **Now the basic parameters are set.  The next step is some particular parameters to the underlying simulation engine, either rmetasim or simcoal.  The three things you can do that are specific to simcoal are historical events, growth rates, and sample times.  We will focus on historical events and growth rates for this tutorial.  First we will define the historical event.  In this simulation, the two populations will have a common ancestral population, so they need to merge at some time in the past.  We will simulate a divergence 50 generations ago.  To do this, click above the population "2" in the graphic.  Then click on the population 1, approximately where in time you want the event to occur.  Here we want it to occur at about 50.


[[https://raw.githubusercontent.com/christianparobek/skeleSim/master/doc/new_screens/Tutorial2/screen7_simcoal_history.JPG]]  


Next is to determine the growth rates.  This requires a calculation based on the simple logistic growth equation.  In simcoal, a population that has been undergoing demographic decline is simulated using an expansion going back in time (the reverse of a decline).  For a population of current size 100 to reach a population size of 1000, 50 generations ago, will require a growth rate of 0.046053.  So type this into the population growth rate box for population 2.  Leave population 1 growth rate as 0 (steady size).

Now your first scenario is ready!


Now that you have defined your first scenario, you can click on the "Current ssClass" tab at the top.  This will show you 'under the hood' all the slots in this object.  You can see all the parameters that you just set by looking at "@ scenarios :List of 1".



**First Save.**  It's now a good point to save the current object.  Just go to the "Actions" tab and click "save skelesim parameters to a file".  Just type in a filename.


Now, to define another scenario, with fewer loci.  What you want to do is keep all the parameters of the scenario the same except change the number of loci.  So go to the "Scenario Conf" tab and click the up arrow next to "which scenario" so that it says "2".  Careful not to click further (3,4,..) as that will create more new scenarios.  Change the number of loci to "10"


And that is all you have to do to create this second scenario.  The unique aspect of skeleSim is that to create a new scenario, just start with one of the existing scenarios, increase the number of scenarios by one, and adjust the parameter you want to change.

Now go back to the "Current ssClass" tab at the top and look over the parameters of each of your simulations to make sure everything is as you'd like it to be.  You should now see 2 entries that say "Formal class 'scenario.params' [package "skeleSim"] with 10 slots".  These are your two scenarios





<center><h1>***Other examples to be completed later*** </h1></center>

****Example 2 (Sean):**** Power analysis type/ method evaluation type. I wanted to compare the power of two bottleneck-detection methods and different sampling strategies, under different models of population decline. I found that for two different models of population decline (instantaneous and gradual), the two methods (M-ratio and heterozygote excess) performed differently. I wanted to, in the end, identify a method that would work well in different situations. Overall the heterozygote excess test was more effective, but both methods were poor under gradual declines. Increasing markers showed increasing power but with somewhat diminishing returns. See Hoban et al 2013 Molecular Ecology

****Example 3 (Sean):**** Power analysis type (sampling). I wanted to compare power of different sampling protocols, but in this case the main variable was timing of samples for temporal monitoring. Similar to example 2, I looked at different models of population decline, and compared SNPs and microsatellites (so, the question of deciding the appropriate genetic marker). See Hoban et al 2014 Evolutionary Applications

****Example 4 (Sean):**** ABC inference. Some colleagues and I wanted to infer the timing of a hybridization event- did hybridization between species occur in recent times, in ancient times, or both recent and ancient times? Has hybridization been continuous or is a more sporadic phenomena? We simulated many scenarios of hybridization rates and timing using ABC, and matched the observed dataset to a simulated model. We found that hybridization occurred in ancient and recent times, but only during inter-glacial (non Ice Age) periods of time.

****Example 5 (Sean):**** prediction of management outcome. I am working with a dataset of hybrids. I am considering different levels of culling (lethal removal) of animals (e.g. culling animals that are admixed above a given structure Q value). I would like to simulate what will happen to the overall population admixture (and population size) if I implement a given culling policy. It would be predicted that the higher the threshold, the more individuals will be removed and the less admixed the population will be in the future. The goal might be to establish a culling policy that results, in ten years time, a population that is only 1% admixed.

