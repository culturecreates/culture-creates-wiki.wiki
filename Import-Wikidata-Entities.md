Steps to import an entity into Artsdata:

1. Open GraphDB 
2. Select Get RDF from URL
3. Enter the URL in the form https://www.wikidata.org/wiki/Special:EntityData/Q107015498.ttl
4. Import into corresponding graph: 
- [http://wikidata.org/organization](https://db.artsdata.ca/resource?uri=http%3A%2F%2Fwikidata.org%2Forganization&role=context)
- [http://wikidata.org/person](https://db.artsdata.ca/resource?uri=http%3A%2F%2Fwikidata.org%2Fperson&role=context)
5. Run the SPARQL to add rdf:type for all P31.
```
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
insert  {  
    graph ?g { ?s a ?o .}
}
where {  
    graph ?g { ?s wdt:P31 ?o .}
} 
```


## To improve
1. Use Databus
2. Trigger post-import process to create address.
