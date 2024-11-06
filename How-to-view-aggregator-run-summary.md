Footlight aggregator is a tool for performing ETL from various sources to the Footlights CMS. When the admin needs to review the summary of successful aggregations, they can access this information in Datadog GUI.

A dashboard has been created in Datadog for the Footlight aggregator and can be accessed [here](https://app.datadoghq.com/dashboard/mx8-jas-ugi/footlight-aggregator-dashboard?fromUser=false&refresh_mode=sliding&from_ts=1730892903223&to_ts=1730896503223&live=true). The dashboard can contain multiple graphs. One of the graphs displays only the summary of each aggregator run. The aggregator can be run on a schedule or triggered manually in GitHub. You can find the aggregator workflows [here](https://github.com/culturecreates/footlight-aggregator/actions).

