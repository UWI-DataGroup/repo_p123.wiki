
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


scdgrowth_001.do / scdgrowth_001.smcl (a) Load static (demographics) and height/weight information from the Jamaican cohort study. (b) Merge with WHO, US, and UK growth standards (c) Create individual-level z-scores based on WHO growth studies (d) Graphic. FOR MEN. Growth-chart of WHO standard growth, with SS and AA genotypes overlaid (e) Graphic. FOR WOMEN. Growth-chart of WHO standard growth, with SS and AA genotypes overlaid

ToDo (a) There are some obvious Ht and Wt errors. We have "trimmed" the dataset for now - in an informal twoway See line 132 for this restriction, that we should discuss with Jamaica