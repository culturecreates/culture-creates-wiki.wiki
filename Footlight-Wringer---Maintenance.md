# Common issues

## exceeded database allocated storage capacity

The Hobby-dev plan limit is 10,000 records.  When this limit is exceeded, INSERTs are blocked.

To make space, delete webpages that have not been updated in more than 6 months:
> heroku run rails console
> 


