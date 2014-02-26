## Description
This indicator build a map of 5° degrees squares catches percent of total catches for the species. An associated RDF file is also produced.

Data can come from [http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas](http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas) using the layer named "i6i7i8_mv".

## Use
```r
library(IRDTunaAtlas)
#fetch data from IRD WFS for indicator I7, with restriction on species="YFT" and year=2000
df <- readData(connectionType="remote", dataType="WFS",
               url="http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas",
               layer="ns11:i6i7i8_mv", 
               ogcFilter='<ogc:Filter xmlns:ogc="http://www.opengis.net/ogc" xmlns:gml="http://www.opengis.net/gml"><ogc:And><ogc:PropertyIsEqualTo><ogc:PropertyName>species</ogc:PropertyName><ogc:Literal>YFT</ogc:Literal></ogc:PropertyIsEqualTo><ogc:PropertyIsEqualTo><ogc:PropertyName>year</ogc:PropertyName><ogc:Literal>2000</ogc:Literal></ogc:PropertyIsEqualTo></ogc:And></ogc:Filter>')

#build the I7 indicator
result <- Atlas_i7_SpeciesMapRelativeCatches(df=df, 
                              geomIdAttributeName="geom_id",
                              yearAttributeName="year", 
                              speciesAttributeName="species",                                         
                              valueAttributeName="value")
```
## Output examples
**CAUTION : following examples are not from real / validated data**
***
Example for Thunnus albacares (yellowfin tuna) on 2000:
![I7 YFT 2000 png](https://raw.github.com/jsubei/WikiResources/master/I7_Thunnus_albacares_2000-2000_32cc4622cefb.png)
[I7 YFT 2000 rdf](https://raw.github.com/jsubei/WikiResources/master/I7_Thunnus_albacares_2000-2000_32cc4622cefb.rdf)