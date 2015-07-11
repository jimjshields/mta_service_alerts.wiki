##Step 1: Save feed, as is
  * Get the alerts XML feed from [[here|http://web.mta.info/status/serviceStatus.txt]], save in a table with just the feed text and the time of scrape
  * Set up cron job to do this regularly (every 5 minutes?) to build up historical data

##Step 2: Parse alerts
  * Using historical data as a guide, parse the alerts for all useful data
    * e.g., Parse every station, line, alert type, etc.

##Step 3: Save parsed alerts in a new table
  * Schema defined in [[Tables wiki page|https://github.com/jimjshields/mta_service_alerts/wiki/Tables]]
  * Consider updates to schema as understanding of data is better