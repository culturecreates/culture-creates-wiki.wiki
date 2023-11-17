Here are the steps to dump data using the Swagger interface.

Start by navigating to the Swagger interface in staging http://staging.api.cms.footlight.io/api/ or production http://api.cms.footlight.io/api/

## Login
2. Use the /login API to login using your CMS email and password (don't forget to click "try it out" to make the fields editable).
3. Copy/paste the access token from the response.
4. Click the authorize button (top right of Swagger page).
5. In the popup, paste your access token and click the "authorize" button, and then close the popup.
<img width="166" alt="Screenshot 2023-11-17 at 12 17 27 PM" src="https://github.com/culturecreates/culture-creates-wiki/assets/419491/a1cf31c0-908b-4f66-bc4f-667fed3aa628">

## Find your calendar ID
1. In the section [Calendar Metadata APIs](https://staging.api.cms.footlight.io/api/#/Calendar%20Metadata%20APIs) use the GET /calendars API to get a list of calendar metadata
2. Find the calendar name in the response and copy the calendar id (needed in next step).

## Download
1. In the section [Miscellaneous APIs](https://staging.api.cms.footlight.io/api/#/Miscellaneous%20APIs) use the /entities/export API.
2. Select the entity class from the drop-down (don't forget to click "try it out" to make the fields editable)
3. Paste the calendar id.
4. Click the "execute" button.
4. In the response, click the "Download file" to download to your local disk.

# Alternatives

It is also possible to use Open API to download data to a CSV. For example, using Google spreadsheets with a free plugin called "API Connector" it is easy to download the publicly available data without any user credentials. This is slightly different from using the Admin API because only published events are available in the Open API, and only the subset of data that is used on front-end calendars. The Admin API includes all events (including draft) and additional data needed for CMS, such as reoccurring events schedules.