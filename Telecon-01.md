Notes Telecon 1, April 7?

**To do list, issues raised on GitHub:**
* to write questions to let the user modify parameters (e.g. ask them if they want to multiply mutation by 10)
* to allow them to skip the questions entirely (choose fastsimcoal or rmetasim) - _discussed_
* to allow them to save their megalist and upload an already-created megalist - _discussed_
* to write documentation: description, vignette, tutorial (appropriate for Team 1's format - use their Rmarkdown template) _discussed_
* to finalize analytical functions/summary stats: tweak according to package updates; include Ne functions from 'HENe'- _discussed_
* to provide example cases and datasets to showcase: power analysis, null models, parameter inference. Try include example SNP, msat, single sequence and multisequence data sets. Try include management/conservation applications, theoretical application (i.e. performance testing of statistics), ... etc.
* to incorporate multiDNA data form for multiple sequences using apex package (will require simulation output in same format, and data form conversion for analyses probably)

**Suggested agenda from Sean:**
* List various small tasks to work on, and assign these - _discussed_
* Discuss large tasks to work on, and how to plan this out - _discussed_
* Discuss how much time does each person have in the next months (e.g. hours per week)
* Decide how often to meet/ skype (e.g. monthly) - _discussed_
* Discuss field-testing skelesim
* Discuss potential future publication/ dissemination
* Decide on and discuss proposal for NIMBioS short visit - _discussed_

**Outcomes from meeting:**
* Meet every two weeks on Google hangouts, Thursdays, Durham time
* Allan and Sean to approach NMBIOS regarding a meeting
* Big task – use S4 class rather than megalist, easier to error-check that parameters etc. are entered appropriately (Allan,Eric)
* Small task - all look into learning more about S4 classes, use tutorials
* Small task – communicate with package developers, provide overview of genetic analysis functions and get working (Libby)
* Medium task - look into how to interrupt an R task after a given amount of time (e.g. to see how many simulations run) [(Michelle)](https://github.com/christianparobek/skeleSim/wiki/Ways-to-stop-the-simulation-runs)
* Small task - enable the ability to skip iterative building of megalist (Eric to build skeleton)
* Big task - ways to curb parameter options available within rmetasim/fastsimcoal. Use a shiny app to help select parameters? (Allan to send the group examples of shiny app; Christian to give it a go)
* Consider inviting others from the wider Hackathon group (or beyond) who have required expertise to collaborate
* Big task - documentation to help users understand parameter choice, simulator options. May be linked to shiny app, might form parts of the vignette. Collate resources, and form a list of questions or issues that the user will need to know about. We will make a page within the wiki to host this list (Sean will create, everyone will add)
* Next step - power analysis workflow. Hold off until we are further along with the null model implementation.
* All get more familiar with GitHub and use it (Hilmar is there to help).  Here are some youtube links from Sean, for practicing GitHub (it takes watching them a few times!  but nice because they walk you through it):
1. https://www.youtube.com/watch?v=73I5dRucCds
2. https://www.youtube.com/watch?v=0fKg7e37bQE
3. https://www.youtube.com/watch?v=Y9XZQO1n_7c
4. https://www.youtube.com/watch?v=oFYyTZwMyAg
5. https://www.youtube.com/watch?v=U8GBXvdmHT4
6. https://www.youtube.com/watch?v=mYjZtU1-u9Y
7. https://www.youtube.com/watch?v=8r_IErxmoUc