# Overview of hosted software

![](https://culturecreates.github.io/artsdata-data-model/images/artsdata-architecture-4.svg)

For documentation on each bubble visit (https://culturecreates.github.io/artsdata-data-model/architecture/overview.html)
## Artsdata Platform
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| GraphDB - triple store | [graphdb-docker](https://github.com/culturecreates/graphdb-docker) | :7200 | (http://3.97.145.197:7200) @Lightsail | [db.artsdata.ca](https://db.artsdata.ca) @Lightsail |
| Artsdata API - Back end | | | | |
| Artsdata - Website | | | | |
| Artsdata Data Model - Docs | | | | |


## Data Providers
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Capacitor - Front end |  [capacitor-app](https://github.com/culturecreates/capacitor-app) |  :4200 | (http://3.97.145.197:4200) @Lightsail | [capacitor.culturecreates.com](capacitor.culturecreates.com) @Heroku |
| Capacitor - Back end | [capacitor-api](https://github.com/culturecreates/capacitor-api) | :3000 | (http://3.97.145.197:3000) @Lightsail | [api.capacitor.culturecreates.com](api.capacitor.culturecreates.com) @Lightsail |
| Footlight - Front end | | | | |
| Footlight CAPACOA - Front end || | | | |
| Footlight - Back end | | | | |
| Wringer - Back end | | | | |
| Data-to-RDF Plugin - Google sheets  | | | | |


## Data Consumers
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture In-Time  | | | | |


## Culture Creates 
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture Creates - Website | | | | |
