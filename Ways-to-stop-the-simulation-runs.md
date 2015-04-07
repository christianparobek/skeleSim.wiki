I'm trying to figure out how to put a .rm document up here. I've got just the text, it's not actually running/'knitting' it. I don't know how to do that...    
Want the ability to stop a simulation   
Will use RMetaSim to test

```{r}
library(rmetasim)
```

#### Based on Time elapsed
Stop the repeat after the elapsed time exceeds a certain amount. Set to 1 but does not match 1 second...      
Using repeat{}

```{r}
# repeat and proc.time() ###
runs <- 1
ptm <- proc.time()
  repeat {
      exampleland <- landscape.new.example()
  is.landscape(exampleland)
  simex <- landscape.simulate(exampleland, 4)
  obshet <- landscape.obs.het(simex)
   # print(obshet)
  runs <- runs + 1
 newptm <- proc.time() - ptm
 # print(newptm)
if(newptm[3] >= 1) break()
  }
proc.time()
runs
```

Learning a shiny to slide the time allowed would be nice. 

### This seems to measure actual time elapsed  
using repeat{} and break()

```{r}
start <- Sys.time()
repeat{
  exampleland <- landscape.new.example()
  is.landscape(exampleland)
  simex <- landscape.simulate(exampleland, 4)
  obshet <- landscape.obs.het(simex)
   # print(obshet)
  runs <- runs + 1
  end <- Sys.time()
  #Time elapsed
  timel <- as.numeric(end-start)
 
if(timel >= 2) break()
  }
proc.time()
runs
```


### Try using while() loop

```{r}
runs <- 1
ptm <- proc.time()
while(newptm[3] < 5) {
  exampleland <- landscape.new.example()
  is.landscape(exampleland)
  simex <- landscape.simulate(exampleland, 4)
  obshet <- landscape.obs.het(simex)
   # print(obshet)
  runs <- runs + 1
 newptm <- proc.time() - ptm
}
runs
```
