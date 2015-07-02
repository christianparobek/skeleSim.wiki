**Notes Teleconference July 2**

Compliments to Allan's work on shiney- great framework we can build on... he will give an hour or so overview/ tutorial in Knoxville, for all of us

Allan started work on simcoal history shiney aspect
* Need to have a function to check simcoal history- is it compliant?  will it coalesce?  Make it elegant
* Need to have an elegant way to modify scenarios (create multiple scenarios, with say one parameter changed)

Libby discussing "which packages to use for doing analyses".  Use new version of strataG
* New gtypes class (using apex)

Graphing- how to present the user the results, especially pairwise FST, etc
* Could show an n by n matrix of distributions plotted
* Could have an n by n table
* strataG way of presenting output values- each row presents the popApopB, columns are sample size per pop, and each diff'n stat... nice because they can see sample size or other statistics

Next steps- hypothesis testing, comparing multiple scenarios, 
* Comparing observed and expected data (next simplest thing after null distribution)
  * Challenge- make sure the population order is the same in the observed and simulated data results
    * way of tagging the populations to make sure they are compared correctly
    * pull labels from their observed dataset (instead of labeling them pop1, pop2)- 2 column matrix
  * This analysis of real data fits right into our workflow, good to make sure its analyzed by same version of analysis program!
    * user input as special case of simulated output

We can all keep thinking on other options of what user would want to do next, after making null distributions

Useful thing to work on- checking simcoal histories for consistency- **Eric will do**