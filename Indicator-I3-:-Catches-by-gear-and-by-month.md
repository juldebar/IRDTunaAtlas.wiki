## Description
This indicator build a graph of catches of a given species for a given year by gear type and by month. Provide comparaison with monthly mean of the 5 previous years. An associated RDF file is also produced.

Data can come from [http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas](http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas) using the layer named "i3_mv".

## Use
```r
library(IRDTunaAtlas)
csv.df <- read.csv("/home/norbert/Boulot/iMarine/WPS/Atlas/CSV/i3.csv", stringsAsFactors=FALSE)
Atlas_i3_SpeciesYearByGearMonth(csv.df, 
                                   yearAttributeName="year",
                                   monthAttributeName="month",
                                   speciesAttributeName="species",
                                   gearTypeAttributeName="gear_type",
                                   valueAttributeName="value",
                                   meanPrev5YearsAttributeName="mean_prev_5_years",
                                   stddevPrev5YearsAttributeName="stddev_prev_5_years")
```
## Output examples
**CAUTION : following examples are not from real / validated data**
***
Example for Thunnus alalunga (Albacore) on 2000:
![I3 ALB 2000](https://raw.github.com/jsubei/WikiResources/master/I3_ALB_2000_467c59e6c3f8.png)
[I3 ALB 2000 rdf](https://raw.github.com/jsubei/WikiResources/master/I3_ALB_2000_467c59e6c3f8.rdf)
***
Example for Thunnus obesus (Bigeye tuna) on 2000:
![I3 BET 2000](https://raw.github.com/jsubei/WikiResources/master/I3_BET_2000_467c14f7095b.png)
[I3 BET 2000 rdf](https://raw.github.com/jsubei/WikiResources/master/I3_BET_2000_467c14f7095b.rdf)