## Description
This indicator produce a graph of annual catches by gear for each species present in the input data. An associated RDF file is also produced.

Data can come from [http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas](http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas) using the layer named "i1i2_mv".

## Use
```r
library(IRDTunaAtlas)
csv.df <- read.csv("/home/norbert/Boulot/iMarine/WPS/Atlas/CSV/i1i2.csv", stringsAsFactors=FALSE)
Atlas_i2_SpeciesByGear(csv.df, 
                        yearAttributeName="year", 
                        gearTypeAttributeName="gear_type", 
                        speciesAttributeName="species", 
                        valueAttributeName="value")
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