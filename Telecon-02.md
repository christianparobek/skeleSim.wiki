Notes Telecon 2, April 24

Christian in absentia, all others present.

**Agenda set ahead of meeting:**

1) Shiny progress update - Christian -_discussed_

2) S4 class update - Eric - _discussed_

3) Other progress reports?

4) Components of getting user input - how are we going to break up and tackle the front end input bits? (This is the biggest black hole for me as there are a lot of moving parts)- _discussed_

5) Back end analytical steps still to do- _discussed_

6) Where do we want to be before the NIMBioS meeting- _to be continued next meeting, first item_

7) Action items for the next two weeks- _see below...._



**Discussed points:**

Each to look over Christian's shiny progress, in own time. Provide feedback if possible (you need 'markdown' package).

Eric to take lead on making decisions regarding structure/slots of S4 class, others to get up to speed, and provide input - any slots missing? Is it collecting all that is necessary? Others classes we need to define to fit into this hierarchy? Specifically, what about the analysis functions? Scenario parameters (can there be a base scenario params class)? Is there some inherent hierarchy to these?... TO DO: everyone think about the hierarchy, and if slots are sufficient.

Prioritize working out what options/slots we will offer users. This will determine the skeleton and workflow; ultimately the structure of the package. For example, if they have several migration matrices they want to use in simulations, how do we best cater to this? Keeping in mind users may be naive to R and/or simulations. Do we cater to them editing the matrix in an interface?

We want to cater to four possibilities/ways in which users can pull in data for their simulations- all cases will create a matrix object will be then moved into the skelesim object: 

(1) existing data in a csv (upload file using read.csv?)
(2) an existing R object (matrix)
(3) user defined matrix via a shiny interface (typing value into every element of an initially empty matrix)
(4) user defined dispersal kernal (or other model in Allan's function) which is used to then populate a migration matrix. Shiny could facilitate uploading of parameter list/options (e.g. choose IBD, island, 1D or 2D).

We want to prioritize getting ONE option up and running. Let's focus on importing an existing matrix. Seems others have used shiny apps to do this. Allan to look into this (that is, using a shiny app to import a matrix and make it into an R object).

Need to coerce user into making decisions about what genetic attributes of the simulations they will be interested in, so summary stats are stored, rather than the raw data. Analysis decisions will be a slot. Make an page on the GitHUB wiki to communicate about these.  Question we haven't tackled- do the users get access to all raw data files or those get erased (for memory sake)- an option?

Discussion on inheritance.

First topic for discussion - target where we want to be by NIMBioS meeting

Meeting times will need to be more frequent possibly. Try meet next week; decide next wednesday.







