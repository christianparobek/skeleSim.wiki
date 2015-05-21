Notes Telecon May 21
Allan, Eric, Michelle, Sean present at start; Christian joined in about 15 minutes in; Libby couldn't connect

Checking in on people's schedules next few weeks (fill in)

Update from last meeting's issues:
* Allan was working on Shiney how to get migration values by typing them into a matrix; _next job_, pull in from a file and have this populate a matrix that can be edited and saved (and eventually put into a slot)
* Michelle wrote up some code for stopping a running process after a time elapsed, for testing how long a run takes; _next job_, to integrate into the simulation workflow
* Sean having looked over current slots in mega-class, suggested that adding loci would be a top priority; Discussion followed about how to make the slot broad enough to encompass multiple simulators- what is in common among simulators (e.g. mutation rate, mutation type/ model, number loci); Discussion of slight difference in how rmetasim treats mutation (per meiotic event)- _didn't decide if this was a concern_
* Christian's shiney progress- discussing the initial start/ Front Page the user will see; would like to have an option to skip the 'guide to choosing a simulator'; Discussion of how this could be a navigation through several pages, possible to skip some unnecessary pages and continue
* _What is our Goal to be at before our NIMBioS meeting?_ Goal is to have a complete functioning series of operations, connected and working: to take in parameters, pass them to simulator, run it in replicates, compile results, visualize them.  This will allow us to have something working that we can build onto at various points- _we want to make sure that at NIMBioS we will each have something to be plugging into_.  So, options for more analyses, a separate pathway other then the null model, etc... (_within a month or so, need to think what tasks will be AT NIMBioS_)

New Discussion points:
Discussion of how to achieve this Goal.  Would help to have the middle part of the workflow (the running simulator and result recording) finished, so we can then work on the front end (parameter input) and back end (analysis and visualization).  
* **Eric will work on completing and organizing scripts for this middle part.**  
* This will involve archiving old/ unneeded scripts and editing others- permission given all around?  
* This middle part will initiate with a populated object of the new class (Christian then working on populating this object using shiney), and will create results, which Libby, Michelle and Sean can pick up on.

For Christian it would be helpful to have a wiki page with proposals for what to include in the shiney front end: what queries from the user, how best to query each parameter (e.g. vectors, matrices, text boxes, drop downs)
* **What are minimum parameters and how do they relate: e.g. if they choose five populations, there should be five boxes for population size; if ten loci, it should ask for/ need ten mutation rates - Seam will start a wiki page for this param list?**
* (nice that shiney is adaptive- it should allow this dynamic)

Regarding Shiney, a discussion of priorities:
* important to compile the "toolkit".  What are possible useful input routines (text box, drop downs) that can be used for most parameters (code to be re-used).
* not to worry so much about layout (e.g. one big page for input or multiple pages)
* **Christian will upload current files and he/ Allan/ others can upload new ideas, new shiney code and we can comment on it**
* **this will go in a shiney folder; Discussion of need to have folders and better organization, possibly hierarchical**

Discussion of branches- probably not needed now.  **Michelle will pull request and merge her branch so its all back in master**

NEXT MEETING- next Thursday at 6 PM Eastern so Christian can "sleep in" a little.  
