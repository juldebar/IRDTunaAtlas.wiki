## Description
This indicator build a graph of catches of a given species for a given year by gear type and by month. Provide comparaison with monthly mean of the 5 previous years. An associated RDF file is also produced.

Data can come from [http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas](http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas) using the layer named "i3_mv".

## Use
```r
library(IRDTunaAtlas)
#fetch data from IRD WFS for indicators I3, with restriction on species="YFT" and year=2000
df <- readData(connectionType="remote", dataType="WFS",
               url="http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/tuna_atlas",
               layer="ns11:i3_mv", 
               ogcFilter='<ogc:Filter xmlns:ogc="http://www.opengis.net/ogc" xmlns:gml="http://www.opengis.net/gml"><ogc:And><ogc:PropertyIsEqualTo><ogc:PropertyName>species</ogc:PropertyName><ogc:Literal>YFT</ogc:Literal></ogc:PropertyIsEqualTo><ogc:PropertyIsEqualTo><ogc:PropertyName>year</ogc:PropertyName><ogc:Literal>2000</ogc:Literal></ogc:PropertyIsEqualTo></ogc:And></ogc:Filter>')

#build the I3 indicator
result <- Atlas_i3_SpeciesYearByGearMonth(df=df, 
                                 yearAttributeName="year", 
                                 monthAttributeName="month",
                                 gearTypeAttributeName="gear_type", 
                                 speciesAttributeName="species", 
                                 valueAttributeName="value",
                                 meanPrev5YearsAttributeName="mean_prev_5_years",
                                 stddevPrev5YearsAttributeName="stddev_prev_5_years")
```
## Output examples
**CAUTION : following examples are not from real / validated data**
***
Example for Thunnus albacares (yellowfin tuna) on 2000:
![I3 YFT 2000](https://raw.github.com/jsubei/WikiResources/master/I3_Thunnus_albacares_2000_32cc4c8b062c.png)
[I3 YFT 2000 rdf](https://raw.github.com/jsubei/WikiResources/master/I3_Thunnus_albacares_2000_32cc4c8b062c.rdf)