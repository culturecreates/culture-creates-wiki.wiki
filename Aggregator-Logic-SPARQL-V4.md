# Aggregator V4 SPARQL
 
## SPARQL

The SPARQL below is used by each workflow in the [footlight-aggregator](https://github.com/culturecreates/footlight-aggregator) repo to fetch events in small batches from Artsdata. A specific graph is targeted. All type schema:Event having sameAs Artsdata ID and schema:EventSeries having at least one sub-event having Artsdata ID.

New in V4 is the use of external URIs returned in the SPAQL for the events and event-series instead of using Artsdata URIs, since many event series are no longer minted in Artsdata.

https://github.com/culturecreates/footlight-aggregator/blob/main/sparql/query-events-v4.sparql

There is also a test single event (testing only - not using by workflow)
https://github.com/culturecreates/footlight-aggregator/blob/main/sparql/query-event-uri-v4.sparql


## Psuedo code

For each source event `<X>` where `<X> sameAs <ArtsdataX>`:
- IF neither `?LOD derivedFrom <X>` AND `?LOD sameAs <ArtsdataX>`  exist in database --> create `<LODX>`
- ELSE IF exists `<LODX> derivedFrom <X>` AND (<LODX> is (in 'draft' state AND edited by current user)) --> update `<LODX>`
- ELSE skip `<X>`

IF event has sub-events:
- If there is only one sub-event left --> remove sub-event


## Aggregator Logic Example

### Datasets
Source A has Event `<A1>` with triple `<A1> sameAs <Artsdata1>`

Source B has event `<B1>` with triple `<B1> sameAs <Artsdata1>`


### First run loading source A

Creates a draft event `<LOD1>` because `<A1>` and `<Artsdata1>` do not exist in CMS.

Data stored in CMS
```
LOD1 derivedFrom <A1>
LOD1 sameAs <Artsdata1>
```
### Second run loading source A

Updates draft `<LOD1>` because there exists `<LOD1> derivedFrom A1`.


### Third run loading source B 
Skips `<B1>` because there is nothing derivedFrom `<B1>` but `<Artsdata1>` is already in CMS.