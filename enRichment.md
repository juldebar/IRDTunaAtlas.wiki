data enrichment from an OPeNDAP dataset

## Description
This process take in parameter a spatio-temporal dataset and an OPeNDAP dataset URL and try to enrich the input dataset with OPeNDAP data.
Input dataset must be point only geometry (actually).

## Use
```r
require(IRDTunaAtlas)
df <- readData(dataType="WFS", url="http://mdst-macroes.ird.fr:8080/constellation/WS/wfs/dbTaggingRTTP?REQUEST=getFeature&SERVICE=WFS&VERSION=2.0.0&typeNames=query_all_schools_biological_datasampling")

enriched.df <- enRichment(data=df, opendapUrl=opendap_url, varName=var_name, timeName=time_name, verbose=FALSE)

```
## Output examples
**CAUTION : following examples are not from real / validated data**
