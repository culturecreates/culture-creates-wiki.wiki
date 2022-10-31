# Common issues

## exceeded database allocated storage capacity

The Hobby-dev plan limit is 10,000 records.  When this limit is exceeded, INSERTs are blocked.

To make space, delete webpages that have not been updated in more than 6 months:
> heroku run rails console

> old = Website.where(updated_at:[Time.now - 10.year..Time.now - 6.months])

> old.count

> old.destroy_all

Note: There will be an error message:  ERROR -- : *** need to delete corresponding statements in knowledge graph when webpage is deleted
This is because there remain references to the deleted webpages in the Artsdata.ca knowledge graph. I recommend leaving the references for now until the point in the future when the Wringer will pass through the Artsdata Databus, at which point the databus will delete the graph with all the old references.
