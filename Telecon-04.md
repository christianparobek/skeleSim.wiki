May, 29
Present: Christian, Allan, Sean, Libby
* We first discussed who will lead on the paper- Tossed that football around a bit without getting volunteers; decided it is best to have first draft written by one of us with the perspective on software use and modeling in general (though all of us could fit this bill).  
* Decided Sean would take the lead communicating to the Hackathon group our intentions (i.e. to Emmanuel regarding our contribution to the special issue)
* Sean will also take the lead as first author, including a first draft (to be worked on later in summer; and Sean is ok with someone else being first author).
* We then revisited the discussion last week on our goal to achieve by our meeting at NIMBioS- what exactly will a running example look like?  We do want our working example to be more than a toy- it would be great to have it interactive, where a user enters in real parameters (rather than hard coded) and gets real results.  We currently nearly have a toy example so we are doing really well.
* Christian has been quite busy and has not yet had the chance to investigate navigation through multiple pages of Shiney; Allan has worked on matrices and Shiney but has not yet uploaded this- Christian and Allan will work together and share Shiney code up on Github
* We would like to request Eric to complete a ‘fleshed out’ instance of a skelesim object that Libby and Michelle can work on (e.g. having a genotypic/ sequence dataset loaded in the object, as well as a replicate number, where the analysis results will go, etc.).  None of us have run the skelesim code but perhaps it will do this already- we each need to try out Eric’s example!
* Libby to communicate with Eric about exact needs: get example simulation output from simulations, so that this can be formatted for analysis functions.
* Libby will also work on catching up on changes to the object as it has gone from a list to a class, and refresh on where her code was since Nescent, then will soon pick back up on where she left off with converting the dataset to the object type needed for each analysis; Libby to communicate with Michelle: re-work existing code that takes output through analysis functions, to work with Eric's new simulator output format.
* Because Eric now has things going really well with simcoal (it calls the software and runs it anyway), Sean will work on taking the object and starting a call to rmetasim- setting up a landscape object etc.
* We can all look at code Eric has archived and maybe mark the stuff we aren’t using as deprecated?  Just to add a comment or archive
* Libby asked how flexible we want the analyses to be (could be infinite number of options);  Libby also mentioned the list of case studies that we initially came up with at Nescent (LINK) and asked which to focus on 
* Decided to focus on null models as our first full run through for SkeleSim; suggested to also possibly focus on msat type formats and analysis functions (at the discretion of Libby and Michelle). The analysis functions would be one type of diversity statistic and differentiation statistic, for example, but limiting to a small number of stats rather than a large number.
* Libby also asked what marker system to focus on- we should leave that up to her and Michelle in terms of which analysis they feel most comfortable with
* Case studies and their related data formats and analysis functions will be extended (as a second priority) once we have a full null model example.
* Sean suggested we implement an 'other' option when analysis functions are offered to the user. This would enable the user to develop their own analysis function, or to use an existing function that we have not included in our options.  This would be simply a text box for the name of their existing R function
* Christian to develop moving to mutliple pages in R shiny.
* There was a call to clean up the GitHub repository: move out redundant code, annotate existing code, join dots etc.
* We discussed what time we each have in the next few weeks- Christian might have a lot because his internet only allows Github!  Allan is pretty free right now except Tuesdays (?).  Libby has a proposal due next week then will have more free time.  Sean has a working group next week then is free after.  
* Scheduled to meet again at the same time, in two weeks: June 11.


