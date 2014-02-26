## Description
This indicator build a map of 5° degrees squares catches of selected species percent of total catches for the all species. An associated RDF file is also produced.

Data can come from [http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas](http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas) using the layer named "i6i7i8_mv".

## Use
```r
library(IRDTunaAtlas)

#fetch data from IRD WFS for indicators I8, with restriction on year=2000
df <- readData(connectionType="remote", dataType="WFS",
               url="http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas",
               layer="ns11:i6i7i8_mv", 
               ogcFilter='<ogc:Filter xmlns:ogc="http://www.opengis.net/ogc" xmlns:gml="http://www.opengis.net/gml"><ogc:PropertyIsEqualTo><ogc:PropertyName>year</ogc:PropertyName><ogc:Literal>2000</ogc:Literal></ogc:PropertyIsEqualTo></ogc:Filter>')

#build the I8 indicator with targeted species = "YFT"
result <- Atlas_i8_SpeciesMapRelativeCatchesOtherSpecies(df=df, 
                                             targetedSpecies="YFT",
                                             geomIdAttributeName="geom_id",
                                             yearAttributeName="year", 
                                             speciesAttributeName="species",                                         
                                             valueAttributeName="value")
```
## Output examples
**CAUTION : following examples are not from real / validated data**
***
Example for Thunnus albacares (yellowfin tuna) on 2000:
![I8 YFT 2000 png](https://raw.github.com/jsubei/WikiResources/master/I8_Thunnus_albacares_2000-2000_32cc71a58dd3.png)
[I8 YFT 2000 rdf](https://raw.github.com/jsubei/WikiResources/master/I8_Thunnus_albacares_2000-2000_32cc71a58dd3.rdf)