# Overview of hosted software

![](https://culturecreates.github.io/artsdata-data-model/images/artsdata-architecture-4.svg)

For documentation on each bubble visit (https://culturecreates.github.io/artsdata-data-model/architecture/overview.html)
## Artsdata Platform
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Artsdata - Website |[artsdata-trifid](https://github.com/culturecreates/artsdata-trifid) | | | [kg.artsdata.ca](http://kg.artsdata.ca) @Heroku |
| Artsdata Data Model - Docs | [artsdata-data-model](https://github.com/culturecreates/artsdata-data-model) | | Auto-deploy| [culturecreates.github.io](https://culturecreates.github.io/artsdata-data-model/) @GitHub Pages|
| Artsdata Ontology - Temporary | | | | [ontology.artsdata.ca](http://ontology.artsdata.ca/Performance) @S3 | 
| GraphDB - Triple store | [graphdb-docker](https://github.com/culturecreates/graphdb-docker) | :7200 | (http://3.97.145.197:7200) @Lightsail | [db.artsdata.ca](https://db.artsdata.ca) @Lightsail |
| Artsdata API - Back end |[artsdata-api](https://github.com/culturecreates/artsdata-api) | | | [api.artsdata.ca](http://api.artsdata.ca) @Heroku  |
| IIIF Image Server - Back end | [footlight-iiif](https://github.com/culturecreates/footlight-iiif) | | | |



## Data Providers
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Capacitor - Front end |  [capacitor-app](https://github.com/culturecreates/capacitor-app) |  :4200 | (http://3.97.145.197:4200) @Lightsail | [capacitor.culturecreates.com](capacitor.culturecreates.com) @Heroku |
| Capacitor - Back end | [capacitor-api](https://github.com/culturecreates/capacitor-api) | :3000 | (http://3.97.145.197:3000) @Lightsail | [api.capacitor.culturecreates.com](api.capacitor.culturecreates.com) @Lightsail |
| Footlight - Front end | | | | |
| Footlight CAPACOA - Front end || | | | |
| Footlight - Back end | | | | |
| Footlight code snippet - Lambda | | | |
| Wringer - Back end | | | | |
| Data-to-RDF Plugin - Google sheets  | | | | |
| Huginn - Agents | | | | |


## Data Consumers
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture In-Time  | | | | |


## Other 
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture Creates - Wordpress |  | | | [www.culturecreates.com](http://www.culturecreates.com) @Lightsail |
