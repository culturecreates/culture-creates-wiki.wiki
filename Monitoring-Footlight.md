# Footlight Monitoring

## Dashboard
* [Footlight logs analysis](https://logentries.com/app/ec02cbb9#/dashboard/92851)
  * Note: Set duration to 7 days. This free service only stores logs for 7 days. 
  * The aborts should be less than 50 per bar, otherwise there is a general problem to look into.
* [Footlight condenser Heroku graphs](https://dashboard.heroku.com/apps/footlight-condenser)
  * Check memory consumption
* [Code snippet V2](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Code-Snippet-V2)
  * This dashboard shows all the times the javascript fires on webpages and hits the AWS Lambda function which calls Footlight Condenser when the url pattern fits and the event is not cached in AWS API Gateway.


