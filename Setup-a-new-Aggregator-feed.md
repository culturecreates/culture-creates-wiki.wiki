Steps on setting up a new calendar.

1. Login to the CMS Admin and create a new calendar (if needed).
2. Pick a graph from Artsdata to load (i.e. http://kg.artsdata.ca/capacoa/artsdata-orion/brantfordsymphony-ca)
3. Create a new user in CMS admin. 
    - Create an email abrantfordorchestra@culturecreates.com, First name:Aggregator, Last Name: Brantford Symphony, User type: guest. 
    - The email naming convention is to start with 'a' followed by the graph id. 
    - Note: cannot edit user name. It is generated from first letter of first name + last name lowercase.
4. Accept user invitation
    - go to CMS's user listing, and copy invitation link
    - open invitation link in your web browser
    - follow instructions to create new password, copy password into clipboard (for next step)
    - accept invitation
7. Add email and password to [spreadsheet](https://github.com/culturecreates/culture-creates-wiki/wiki/Aggregator-sources-and-users) "Aggregator user credentials"
8. OPTIONAL: Create mapping file (copy blank-mapping.json)
9. Create a workflow (copy any existing workflow).
    - edit the name of the workflow
    - aggregator_username using email VAR (create as Github action var)
    - aggregator_password using password SECRET(create as Github action secret)
    - footlight_calendar_id using slug (or id also works)
    - source_url using graph URI from Artsdata
    - mapping_file_url should be commented out if no mapping file exists
10. Run workflow.


Check for errors in Datadog logs:

https://app.datadoghq.com/logs/livetail (credentials needed seperately)


