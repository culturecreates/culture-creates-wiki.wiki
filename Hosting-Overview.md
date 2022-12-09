# Overview of hosted software

![](https://culturecreates.github.io/artsdata-data-model/images/artsdata-architecture-4.svg)

For documentation on each bubble visit (https://culturecreates.github.io/artsdata-data-model/architecture/overview.html)
## Artsdata Platform
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Artsdata - Website |[artsdata-trifid](https://github.com/culturecreates/artsdata-trifid) | | [artsdata-trifid-staging](https://artsdata-trifid-staging.herokuapp.com) @Heroku (CI) | [kg.artsdata.ca](http://kg.artsdata.ca) @Heroku |
| Artsdata Data Model - Docs | [artsdata-data-model](https://github.com/culturecreates/artsdata-data-model) | | | [culturecreates.github.io](https://culturecreates.github.io/artsdata-data-model/) @GitHub Pages (CI)|
| Artsdata Ontology - Temporary |[ldfi-ontology](https://gitlab.com/linked-digital-future/ldfi-ontology) | | | [ontology.artsdata.ca](http://ontology.artsdata.ca/Performance) @S3 | 
| GraphDB - Triple store | [graphdb-docker](https://github.com/culturecreates/graphdb-docker) | :7200 | (http://3.97.145.197:7200) @Lightsail | [db.artsdata.ca](https://db.artsdata.ca) @Lightsail |
| Artsdata API - Back end |[artsdata-api](https://github.com/culturecreates/artsdata-api) | :3003 | [artsdata-api-staging](https://artsdata-api-staging.herokuapp.com/) @Heroku | [api.artsdata.ca](http://api.artsdata.ca) @Heroku  |

## Footlight Calendar
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Footlight CMS App (Front end) |[footlight-app](https://github.com/culturecreates/footlight-app) | :3000 |  http://staging.cms.footlight.io @S3 | http://cms.footlight.io @S3  |
| Footlight Calendar Vanilla App (Front end) |[footlight-calendar-app](https://github.com/culturecreates/footlight-calendar-app) | :3000 |  (http://footlight-calendar-app-staging.herokuapp.com) @Heroku |http://footlight-calendar-app.herokuapp.com @Heroku  |
| Footlight Calendar OLD Admin App (Front end) |[footlight-admin](https://github.com/culturecreates/footlight-admin) | :3000 |  (http://footlight-admin-staging.herokuapp.com) @Heroku | http://footlight-admin.herokuapp.com @Heroku |
| Footlight Calendar API (Back end) |[footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api)  |  :3000|  https://staging.api.cms.footlight.io/api @Lightsail | https://api.cms.footlight.io/api @Lightsail |
| Footlight Open API (Back end) | |  :3030| https://staging.api.footlight.io/api @Lightsail  | https://api.footlight.io/api @Lightsail |
| IIIF Image Server |[iiif-image-server](https://github.com/culturecreates/iiif-image-server) | :8182 |   http://3.96.80.223:8182 @EC2 | http://3.96.80.223:8182 @EC2  |


## Data Providers
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Capacitor - Front end |  [capacitor-app](https://github.com/culturecreates/capacitor-app) |  :4200 | [capacitor-frontend-staging](http://capacitor-frontend-staging.herokuapp.com) @Heroku or  (http://3.96.80.223:4200) @Lightsail | [capacitor.culturecreates.com](http://capacitor.culturecreates.com) @Heroku |
| Capacitor - Back end | [capacitor-api](https://github.com/culturecreates/capacitor-api) | :3000 | (http://3.96.80.223:3000) @Lightsail | [api.capacitor.culturecreates.com](http://api.capacitor.culturecreates.com) @EC2 |
| Footlight Console |[artsdata-console](https://gitlab.com/culture-creates/artsdata-console) | :3001 | | [console.artsdata.ca](https://console.artsdata.ca) @Heroku |
| Footlight Console - CAPACOA skin |[footlight-console](https://gitlab.com/linked-digital-future/footlight-console)| :3001 | | | |
| Condenser |[footlight-condenser](https://gitlab.com/culture-creates/footlight-condenser) | :3000 | |[footlight-condenser](https://footlight-condenser.herokuapp.com) @Heroku |
| Footlight code snippet - Lambda | [footlight-condenser](https://gitlab.com/culture-creates/footlight-condenser/-/tree/master/lib/assets) | | | [cc_codesnippet_v2](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/cc_codesnippet_v2?tab=code) @AWS Lamda
| Wringer | [footlight-wringer](https://bitbucket.org/culturecreates/footlight-wringer/)| :3009 | | [footlight-wringer](http://footlight-wringer.herokuapp.com) @Heroku |
| Data-to-RDF Plugin - Google sheets  |[data-to-rdf](https://gitlab.com/culture-creates/data-to-rdf) | | | |
| Huginn - Agents | [huginn](https://github.com/huginn/huginn) | | | [huginn-staging.herokuapp.com](https://huginn-staging.herokuapp.com) @Heroku | 


## Data Consumers
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture In-Time  |[culture-intime](https://github.com/culturecreates/Culture-inTime)|:3000 | https://culture-intime-staging.herokuapp.com @Heroku |https://culture-intime-production.herokuapp.com @Heroku |
| Culture In-Time GraphDb  |[graphdb-docker](https://github.com/culturecreates/graphdb-docker) | :7200 | (http://99.79.129.47) repo:culture-intime-staging @Lightsail | (http://99.79.129.47) repo:culture-intime-production @Lightsail |
| Culture Porter - Mobile App | [culture-app](https://bitbucket.org/culturecreates/culture-app) |||
| Artbi - Curated Events | [culture-porter](https://bitbucket.org/culturecreates/culture-porter) |||
| NAC Chat Bot - DialogAI | [nac-bot-fulfillment](https://bitbucket.org/culturecreates/nac-bot-fulfillment/)

## Other 
|Product Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture Creates - Wordpress |  | | | [www.culturecreates.com](http://www.culturecreates.com) @Lightsail |
| Named Entity Extraction - R&D | [gradiant-ai-ner](https://gitlab.com/culture-creates/gradiant-ai-ner) |||
| NAC Chat Bot - Integration Tests | [nac-chat-bot-integration-tests](https://gitlab.com/culture-creates/nac-chat-bot-integration-tests) |||

