# Aggregator V4 SPARQL
 
## SPARQL

Batch events (used by Workflows)
https://github.com/culturecreates/footlight-aggregator/blob/main/sparql/query-events-v4.sparql

There is also a test single event (testing only - not using by workflow)
https://github.com/culturecreates/footlight-aggregator/blob/main/sparql/query-event-uri-v4.sparql


## Aggregator Logic

### Datasets
Source A has Event A1 with triple `A1 sameAs Artsdata1`

Source B has event B1 with triple `B1 sameAs Artsdata1`


### First run loading source A

Creates a draft event LOD1 because A1 and Artsdata1 do not exist in CMS.

Data stored in CMS
    - `LOD1 derivedFrom A1` 
    - `LOD1 sameAs Artsdata1`

### Second run loading source A

Updates draft LOD1 because there exists `LOD1 derivedFrom A1`.


### Third run loading source B 
Skips B1 because there is nothing derivedFrom B1 and Artsdata1 is already in CMS.