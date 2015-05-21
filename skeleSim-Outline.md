# Flow/Outline of skeleSim Code

## 1) Choose a Simulator (`sim.choice`)
Present user with series of yes/no questions. The result is a weighting of a whether a coalescent or forward-time simulator is required or suggested.

## 2) Collect Generic Parameters(`load.params`)
Load `skeleSim.params` object. Slots are defined as:

- `@title`: a title for the simulation. Used in labelling of output files.
- `@date`: datestamp for the simulation.
- `@quiet`: logical determining whether to limit progress reports.
- `@question`: a single character representing type of analytical question being addressed. Can be one of: (n)ull, p(o)wer, (p)erformance.
- `@simulator`: a single character representing which type of simulator to use. Can be one of: (c)oalescent or (f)orward-time.
- `@user.has.data`: logical recording whether or not the user has supplied data.
- `@scenarios`: a list of `scenario.params` objects. Each element represents a single scenario and contains all parameters needed for a simulator run.
- `@num.reps`: number of replicates to run.
- `@sim.func`: a function that runs one replicate of the simulator. Must take and return only a `skeleSim.params` object.
- `@last.sample`: result of last call to `sim.func`.
- `@rep.analysis.func`: a function that analyzes the results of one simulation replicate.
- `@rep.result`: result from last call to `rep.analysis.func`.
- `@analysis.results`: a matrix containing result of all replicate analyses.
- `@sim.summary.func`: a function to summarize `rep.analysis`.
- `@summary.results`: a list containing result from call to `sim.summary.func`.

## 3) Collect Scenario Parameters
Load parameters for each scenario for a simulator run into the `@scenario` slot. Contains the following slots:

- `@num.pops`: number of populations.
- `@pop.size`: a vector \code{num.pop} long giving size of each populaiton.
- `@sample.size`: a vector \code{num.pop} long giving the number of samples to take from each population.
- `@migration`: a `num.pop` x `num.pop` matrix giving the migration rates between each population.
- `@simulator.params` an object storing simulator-specific parameters. Can be a list or a simulator-specific class.

This function should validate all parameters at the end to ensure that the simulation is ready to run.

## 4) Test-Run Simulator to Estimate Time

## 5) Run Simulator Iterations (`sim.iterator`)
Runs `num.reps` iterations of the simulator for each scenario.

Executes `sim.func` which runs one replicate of the simulator and loads results into `last.sample`.

Executes `rep.analysis.func` which analyzes the results in `last.sample`.

Result vector from all replicates stored in `analysis.results`.

## 6) Summarize Simulator Results (`sim.summary.func`)
`plot.all.stats` plots distributions of statistics.

`summary.table.stats` writes summary tables of statistics.
