# Context

When a new member is added to the CAPACOA member directly, and there is no existing Artsdata ID for that member organization, then the link in the CAPACOA member directory will not work. The Artsdata ID is missing even though the name appears.

# Fix

To fix a broken link in the CAPACOA member directory because there is no Artsdata ID, follow these steps to mint a new Artsdata ID:
1. Open the [Culture Creates Data-to-RDF](https://docs.google.com/spreadsheets/d/1ept4pBz8sjDn0eS-AqPQBo-U-l-wdXoTDNNR-sU5LCc/edit#gid=197933808) spreadsheet
2. Make sure you are on the tab "Artsdata_Minted".
3. Add a row at the bottom to mint a new ID. Be sure to include the new artsdata id `adr:K14-###` and `schema:Organization` and the name of the company in english, french or both. You can also include a history and a locality if desired for context in case we need to trouble shoot later.
4. Push to Artsdata using the button "Push Data" (use the Data-to-RDF menu to show sidebar)

--> wait 24 hrs 

OR

--> manually refresh by going to the [admin page](https://test.capacoa.ca/en/artsdata-admin/) on test.capacoa.ca, click the "Reload CAPACOA database" button, and wait for 15 min. Refresh the [admin page] to clear the WordPress cache (no need to click the buttons "Reload CAPACOA database" again, just the act of going to the admin page clears the cache. Then try again to check the [member directory](https://test.capacoa.ca/en/membership/directory/).  The shortcode plugin always uses data from Artsdata, so it doesn't matter if you are on test.capacoa.ca or the production site capacoa.ca.

