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
Example for Thunnus alalunga (Albacore):
![I2 ALB](https://raw.github.com/jsubei/WikiResources/master/I2_ALB_381165a6211c.png)
[I2 ALB rdf](https://raw.github.com/jsubei/WikiResources/master/I2_ALB_381165a6211c.rdf)
***
Example for Thunnus obesus (Bigeye tuna):
![I2 BET](https://raw.github.com/jsubei/WikiResources/master/I2_BET_38117b04b67e.png)
[I2 BET rdf](https://raw.github.com/jsubei/WikiResources/master/I2_BET_38117b04b67e.rdf)