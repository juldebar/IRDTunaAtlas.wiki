## Description
This indicator build a graph of relative contribution of size frequencies in catches for a species by school type. An associated RDF file is also produced.

Data can come from [http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas](http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas) using the layer named "i9i10_mv".

## Use
```r
library(IRDTunaAtlas)

#fetch data from IRD WFS for indicators I9, with restriction on species="YFT" and year=2000
df <- readData(connectionType="remote", dataType="WFS",
               url="http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas",
               layer="ns11:i9i10_mv", 
               ogcFilter='<ogc:Filter xmlns:ogc="http://www.opengis.net/ogc" xmlns:gml="http://www.opengis.net/gml"><ogc:And><ogc:PropertyIsEqualTo><ogc:PropertyName>species</ogc:PropertyName><ogc:Literal>YFT</ogc:Literal></ogc:PropertyIsEqualTo><ogc:PropertyIsEqualTo><ogc:PropertyName>year</ogc:PropertyName><ogc:Literal>2000</ogc:Literal></ogc:PropertyIsEqualTo></ogc:And></ogc:Filter>')

#build the I9 indicator
result <- Atlas_i9_RelativeSizeFrequenciesBySchoolType(df=df, 
                                                         yearAttributeName="year", 
                                                         speciesAttributeName="species", 
                                                         schoolAttributeName="school",
                                                         sizeClassLowerBoundAttributeName="class_low",
                                                         sizeClassUpperBoundAttributeName="class_up",
                                                         fishCountAttributeName="fish_count")
```
## Output examples
**CAUTION : following examples are not from real / validated data**
***
Example for Thunnus albacares (yellowfin tuna) on 2000:
![I9 YFT 2000 png](https://raw.github.com/jsubei/WikiResources/master/I9_Thunnus_albacares_2000-2000_32cc57166796.png)
[I9 YFT 2000 rdf](https://raw.github.com/jsubei/WikiResources/master/I9_Thunnus_albacares_2000-2000_32cc57166796.rdf)