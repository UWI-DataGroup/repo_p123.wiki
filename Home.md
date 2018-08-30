
> ## Welcome to the `repo_p123` wiki  
___
### Project p123 (SCD growth). Algorithm repository  
  
#### **Analysis Lead:** Christina Howitt  
#### **Contributor:** Ian Hambleton
___

We investigate the effects of growth on selected sickle cell disease outcomes. We do this in two ways:
- The effect of early life growth on outcomes at 10-years of age
- The effect of childhood growth (to 18-years) on later-life outcomes

An initial analysis was performed by ian Hambleton in (ahem...) 2004. We now update this analysis, with a view to publication.

The repository contains the following Stata algorithms:
  
|Do file|Description|
|:---|:---|
|`scdgrowth_001.do`|Does the following:<br> - Load static (demographics) and ht/wt information from the Jamaican cohort study<br> - Merge with WHO, US, and UK growth standards<br> - Create individual-level z-scores based on WHO growth studies<br> - Graphic (men). Growth-chart of WHO standard growth, with SS and AA genotypes overlaid <br> - Graphic. (women). Growth-chart of WHO standard growth, with SS and AA genotypes overlaid.

***IMPORTANT***
There are some obvious Ht and Wt errors. 
We have "trimmed" the dataset for now - in an informal way.
See `scdgrowth_001.do` --> `line 132` for this restriction, and we should discuss with Jamaica.
