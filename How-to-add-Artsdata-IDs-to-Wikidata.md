1. Search for all People in Artsdata that have a Wikidata ID
2. Using the resulting list, do a federated SPARQL to check if any Wikidata people are missing Artsdata IDs
3. IF there are missing Artsdata IDs then obtain a list of Artsdata IDs and Wikidata IDs
4. Load the list into OpenRefine
5. Reconcile the People and then create a Schema with wd_uri as the subject, artsdataID as the predicate, and ad_id as the object. Add the 2 references as well.
![](https://github.com/culturecreates/culture-creates-wiki/blob/91c6479bc4f3318de716b52a52cd1c650301a940/Screen%20Shot%202021-08-11%20at%202.52.22%20PM.png)
6. Upload the Artsdata IDs to Wikidata by clicking "upload edits to Wikidata" from the Wikidata extensions drop down menu.
![](https://github.com/culturecreates/culture-creates-wiki/blob/91c6479bc4f3318de716b52a52cd1c650301a940/Screen%20Shot%202021-08-11%20at%202.53.03%20PM.png)