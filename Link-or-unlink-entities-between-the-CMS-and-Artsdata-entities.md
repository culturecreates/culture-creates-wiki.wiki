Linking / Unlinking Artsdata entities in the CMS

Script:

[This script](https://github.com/culturecreates/footlight-aggregator/blob/main/script/sync-artsdata-ids/sync-artsdata-ids.py) syncs URIs in CMS by running SPARQL queries on Artsdata.

1. Adding Artsdata URIs to CMS: The script gets a list of CMS entities (Collections: Events, Places, Organizations, People) missing a link to an Artsdata URI. If everything is linked, then the list is empty. If the list is not empty, it passes the list of CMS URIs (Example: http://lod.footlight.io/resource/UUID) to reconcile-entities.sparql, which returns the matching Artsdata IDs by looking up the CMS URIs previously loaded into Artsdata. Finally, the script adds the Artsdata URIs to CMS.

2. Removing Artsdata URIs from CMS Events: The script queries Artsdata using unlink-entities.sparql, which returns a list of CMS and Artsdata Events that are linked together but have different startDates. This indicates that an event in CMS is incorrectly linked to Artsdata. The script removes the incorrect Artsdata URIs from CMS.

Note:
The Footlight CMS doesn’t remove any Artsdata links when updating an entity. Therefore, the script mentioned above is ultimately responsible for unlinking Artsdata URIs. At the same time, the CMS removes Artsdata URIs from events that are duplicated from the same calendar because no two entities of the same type can have the same Artsdata URIs.

Workflow execution:

The workflow [Sync Artsdata ids with CMS entities](https://github.com/culturecreates/footlight-aggregator/actions/workflows/sync-artsdata-ids.yml) is executed daily at 12:00 AM UTC.

Reference:
1. [README.md](https://github.com/culturecreates/footlight-aggregator/tree/main/script/sync-artsdata-ids) file for the script