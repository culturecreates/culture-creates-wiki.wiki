The following steps are for People, but the same can be repeated for schema:Place and schema:Organization by changing the SPARQL.
1. Search for all People in Artsdata that have a Wikidata ID and that are missing a link from Wikidata back to Artsdata using this federated [SPARQL for People](https://raw.githubusercontent.com/culturecreates/sparql-library/1cc4d854de659645a080d8a431e9d55c3a85131e/artsdata/wikidata/get-wikidata-people-missing-adid.sparql) 
1. Load the list into OpenRefine
1. Reconcile the People and then create a Schema with "wd_uri" as the subject, "P7627 (Artsdata.ca ID)" as the predicate, and "ad_id" as the object. Add the 2 references as shown in the image.
![](https://github.com/culturecreates/culture-creates-wiki/blob/91c6479bc4f3318de716b52a52cd1c650301a940/Screen%20Shot%202021-08-11%20at%202.52.22%20PM.png)
1. Upload the Artsdata IDs to Wikidata by clicking "upload edits to Wikidata" from the Wikidata extensions drop down menu.
![](https://github.com/culturecreates/culture-creates-wiki/blob/91c6479bc4f3318de716b52a52cd1c650301a940/Screen%20Shot%202021-08-11%20at%202.53.03%20PM.png)


### Wikidata Schema
Optionally you can import this Schema into OpenRefine to accomplish the same steps as above, but be sure to update the retrieved date in the JSON.
`{"itemDocuments":[{"subject":{"type":"wbitemvariable","columnName":"wd_uri"},"nameDescs":[],"statementGroups":[{"property":{"type":"wbpropconstant","pid":"P7627","label":"Artsdata.ca ID","datatype":"external-id"},"statements":[{"value":{"type":"wbstringvariable","columnName":"ad_id"},"qualifiers":[],"references":[{"snaks":[{"prop":{"type":"wbpropconstant","pid":"P813","label":"retrieved","datatype":"time"},"value":{"type":"wbdateconstant","value":"2021-08-11"}},{"prop":{"type":"wbpropconstant","pid":"P248","label":"stated in","datatype":"wikibase-item"},"value":{"type":"wbitemconstant","qid":"Q76180364","label":"Artsdata.ca"}}]}]}]}]}]}`