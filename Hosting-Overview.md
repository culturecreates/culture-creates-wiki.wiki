This section describes Culture Creates hosting for all products and services.

[Backup and emergency restore plans](https://docs.google.com/document/d/1gN9y_mrOY7qZv47OeLNxoSjB8NJX5oeMnDGfY09nuNs/edit#heading=h.stawuovas70h) - Document of backups and monitoring tools

## Service Level Agreement

Clients deserve 100% uptime. We do everything to make that happen.

## Maintenance Window

Unscheduled maintenance updates for bug fixes and patches happen between 1 AM and 4 AM on any day. A deployment typically take under 5 minutes. Maximum downtime if maintenance update fails is 15 min (time to re-deploy previous version). 

Large maintenance updates, or updates during the daytime will be scheduled in advance.

## Escalation Procedure

When a service is clearly down and unavailable for over 10 minutes:

1. If you have access to Culture Creates Slack: add a flashing light (:rotating light:) siren icon 🚨 to the Footlight CMS channel to alert everyone at Culture Creates.
2. Call the Culture Creates tech support escalation number:

Call +1-514-316-6976



> During daytime hours 9am ET - 5pm ET:
>   1. Forwards to Gregory's cell phone.
>   2. If Gregory does not answer it forwards to Caitlin's cell phone (pending approval from Caitlin)
>   3. If there is no answer, please leave a voice message. This will send an email to the support team with the recording.
>
> During evening hours 5pm ET - 10pm ET:
>    1. Please leave a voice message. This will send an email to the support team with the recording.
>   
> During night hours (day in India) 10pm ET - 9am ET:
>   1. Forwards to support in India to Suhail's cell phone (pending approval from Suhail)
>   2. If there is no answer, please leave a voice message. This will send an email to the support team with the recording.


### Incident Reports

For any incident in a product or service please fill out an incident report after the incident has been resolved.
https://github.com/culturecreates/incident-reports


# Lightsail Instances (ca-central-1)

Last verified 2026-11-08. The **Lightsail instance tags are the source of truth** for what each server runs. Check them with `aws lightsail get-instances --query 'instances[].[name,publicIpAddress,tags]'`, and update this table whenever the tags change.

| Instance | Tags | Source Control | Hostname(s) |
| -- | -- | -- | -- |
| production-server-7 | footlight-admin-api, footlight-database | [footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api) (`footlight-admin-api/`) + MongoDB | api-cms.footlight.io |
| production-server-4 | footlight-open-api | [footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api) (`footlight-open-api/`) | api.footlight.io |
| production-server-5 | footlight-image-server | [iiif-image-server](https://github.com/culturecreates/iiif-image-server) | images.footlight.io |
| production-server-3 | db.artsdata.ca, graphdb | [graphdb-docker-compose](https://github.com/culturecreates/graphdb-docker-compose) | db.artsdata.ca |
| staging-server-1 | footlight-admin-api, footlight-database, image-server | [footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api) (`footlight-admin-api/`) + MongoDB, [iiif-image-server](https://github.com/culturecreates/iiif-image-server) | staging-api-cms.footlight.io, staging-images.footlight.io |
| staging-server-3 | footlight-open-api | [footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api) (`footlight-open-api/`) | staging-api.footlight.io |
| staging-server-4 | GraphDB=10, staging.db.artsdata.ca | [graphdb-docker-compose](https://github.com/culturecreates/graphdb-docker-compose) | staging-db.artsdata.ca |
| corporate-website-new | *(none)* | WordPress (Bitnami) | www.culturecreates.com |

Static IP names don't match the instances they are attached to (for example, `production-server-3-static-ip` is attached to production-server-7). Check the `attachedTo` field rather than the name.

# Servers grouped by Product

## Artsdata Platform

For documentation on Artsdata platform visit (https://culturecreates.github.io/artsdata-data-model/architecture/overview.html)

| Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Artsdata - Nebula |[nebula](https://github.com/culturecreates/nebula) | |  [staging-kg.artsdata.ca](https://staging-kg.artsdata.ca) @Heroku user:artsdata pass:staging | [kg.artsdata.ca](https://kg.artsdata.ca) @Heroku |
| Artsdata - Trifid/YASGUI |[artsdata-trifid](https://github.com/culturecreates/artsdata-trifid) | | | https://artsdata-trifid-production.herokuapp.com/sparql/ @Heroku |
| Artsdata Data Model - Docs | [artsdata-data-model](https://github.com/culturecreates/artsdata-data-model) | | | [docs.artsdata.ca](https://docs.artsdata.ca) @GitHub Pages (CI) |
| Artsdata Ontology - Temporary |[ldfi-ontology](https://gitlab.com/linked-digital-future/ldfi-ontology) | | | [ontology.artsdata.ca](http://ontology.artsdata.ca/Performance) @S3 | 
| GraphDB - Triple store | [graphdb-docker-compose](https://github.com/culturecreates/graphdb-docker-compose) | :7200 | [staging-db.artsdata.ca](https://staging-db.artsdata.ca) Lightsail: [staging-server-4](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/staging-server-4/connect) Config: 8 GB RAM, 160 GB SSD | [db.artsdata.ca](https://db.artsdata.ca) Lightsail: [production-server-3](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/production-server-3/connect) Config: 16 GB RAM, 160 GB SSD |
| Artsdata API  |[artsdata-api](https://github.com/culturecreates/artsdata-api) | :3005 | [staging.api.artsdata.ca](https://staging.api.artsdata.ca/) @Heroku | [api.artsdata.ca](http://api.artsdata.ca) @Heroku  |
| Reconciliation API |[artsdata-reconciliation](https://github.com/culturecreates/artsdata-reconciliation) |  | [staging-recon.artsdata.ca](https://staging-recon.artsdata.ca/) @Heroku | [recon.artsdata.ca](http://recon.artsdata.ca) @Heroku  |
| iCal API |[artsdata-ical](https://github.com/culturecreates/artsdata-ical) |  | | [ical.artsdata.ca](https://ical.artsdata.ca/api) @Heroku  |

## Footlight CMS
| Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Footlight CMS (Front end) |[footlight-app](https://github.com/culturecreates/footlight-app) | :80 |  https://staging-cms.footlight.io @S3 | https://cms.footlight.io @S3  |
| Footlight Calendar API (Back end) |[footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api) (`footlight-admin-api/`) |  :3000|  https://staging-api-cms.footlight.io/api Lightsail: [staging-server-1](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/staging-server-1/connect) Config: 8 GB RAM, 2 vCPUs, 160 GB SSD | https://api-cms.footlight.io/api Lightsail: [production-server-7](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/production-server-7/connect) Config: 8 GB RAM, 2 vCPUs, 160 GB SSD |
| Footlight Open API (Back end) | [footlight-calendar-api](https://github.com/culturecreates/footlight-calendar-api) (`footlight-open-api/`) |  :3030| https://staging-api.footlight.io/api Lightsail: [staging-server-3](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/staging-server-3/connect) Config: 4 GB RAM, 2 vCPUs, 80 GB SSD| https://api.footlight.io/api Lightsail: [production-server-4](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/production-server-4/connect) Config: 4 GB RAM, 2 vCPUs, 80 GB SSD |
| Footlight Database (Mongo DB) | |  :27017| Lightsail: [staging-server-1](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/staging-server-1/connect) | Lightsail: [production-server-7](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/production-server-7/connect) |
| IIIF Image Server |[iiif-image-server](https://github.com/culturecreates/iiif-image-server) | :8182 |   https://staging-images.footlight.io (direct: http://3.96.80.223:8182)    Lightsail: [staging-server-1](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/staging-server-1/connect) | https://images.footlight.io     Lightsail: [production-server-5](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/production-server-5/connect) Config: 4 GB RAM, 2 vCPUs, 80 GB SSD |

### Cloudflare (footlight.io)

All `*.footlight.io` hostnames are proxied by Cloudflare, so DNS does not show the origin server; use the tables above.

* Zone SSL/TLS mode must be **Full**. **Flexible** causes an infinite 301 redirect loop on every footlight.io site, because nginx on the origin servers redirects HTTP to HTTPS. This caused a production outage on 2026-11-07.
* `images.footlight.io` has a Cloudflare **Configuration Rule** setting SSL to **Flexible**, because the IIIF image server only serves HTTP. Without this rule, images that aren't cached return error 521.


## Other Data Pipelines
| Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Capacitor - Front end |  [capacitor-app](https://github.com/culturecreates/capacitor-app) |  :4200 | [capacitor-frontend-staging](http://capacitor-frontend-staging.herokuapp.com) @Heroku (port 4200 on staging-server-1 is closed as of 2026-11-08) | [capacitor.culturecreates.com](http://capacitor.culturecreates.com) @Heroku (not resolving as of 2026-11-08) |
| Capacitor - Back end | [capacitor-api](https://github.com/culturecreates/capacitor-api) | :3000 | (port 3000 on staging-server-1 is closed as of 2026-11-08) | api.capacitor.culturecreates.com @EC2 (no DNS record as of 2026-11-08) |
| Footlight Console |[footlight-console](https://github.com/culturecreates/footlight-console) | :3001 | | [console.footlight.io](https://console.footlight.io) @Heroku |
| Footlight Console - CAPACOA skin |[linked-digital-future/footlight-console](https://gitlab.com/linked-digital-future/footlight-console)| :3001 | | | |
| Condenser |[footlight-condenser](https://github.com/culturecreates/footlight-condenser) | :3000 | |[footlight-condenser](https://footlight-condenser.herokuapp.com) @Heroku |
| Footlight code snippet - Lambda | [footlight-condenser](https://gitlab.com/culture-creates/footlight-condenser/-/tree/master/lib/assets) | | | [cc_codesnippet_v2](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/cc_codesnippet_v2?tab=code) @AWS Lamda
| Wringer | [footlight-wringer](https://github.com/culturecreates/footlight-wringer)| :3009 | | [footlight-wringer](http://footlight-wringer.herokuapp.com) @Heroku |
| Data-to-RDF Plugin - Google sheets  |[artsdata-google-workspace-data-to-rdf](https://github.com/culturecreates/artsdata-google-workspace-data-to-rdf) | | | |
| Huginn - Agents | [huginn](https://github.com/huginn/huginn) | | | [huginn-staging.herokuapp.com](https://huginn-staging.herokuapp.com) @Heroku | 


## Data Consumers
| Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture In-Time  |[culture-intime](https://github.com/culturecreates/Culture-inTime)|:3000 | https://culture-intime-staging.herokuapp.com @Heroku |https://culture-intime-production.herokuapp.com @Heroku |
| Culture In-Time GraphDb  |[graphdb-docker](https://github.com/culturecreates/graphdb-docker) | :7200 | No longer hosted (as of 2026-11-08 there is no Lightsail instance; static IP 99.79.129.47 is unattached) | No longer hosted (see staging) |
| Culture Porter - Mobile App | [culture-app](https://bitbucket.org/culturecreates/culture-app) |||
| Artbi - Curated Events | [culture-porter](https://bitbucket.org/culturecreates/culture-porter) |||
| NAC Chat Bot - DialogAI | [nac-bot-fulfillment](https://bitbucket.org/culturecreates/nac-bot-fulfillment/)

## Other 
| Name | Source Control | Dev Ports | Staging | Production |
| -- | -- | -- | -- | -- | 
| Culture Creates - Wordpress |  | | | [www.culturecreates.com](http://www.culturecreates.com) Lightsail: [corporate-website-new](https://lightsail.aws.amazon.com/ls/webapp/ca-central-1/instances/corporate-website-new/connect) (Bitnami WordPress, 1 GB RAM) |
| Named Entity Extraction - R&D | [gradiant-ai-ner](https://gitlab.com/culture-creates/gradiant-ai-ner) |||
| NAC Chat Bot - Integration Tests | [nac-chat-bot-integration-tests](https://gitlab.com/culture-creates/nac-chat-bot-integration-tests) |||

