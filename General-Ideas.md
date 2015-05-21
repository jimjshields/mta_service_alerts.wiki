As this is an evolving project, we can use this space for general ideas about data structure(s), organization, use cases, and any other items we think may be useful. Once we decide to actually go forward with an idea (like a new table), would suggest moving it to the appropriate wiki page for that item.

# Use Cases
- _QueryAlertsByStation_  
I can see a use case whereby an entity would want to query against a station and know if there are *any* alerts affecting that station, regardless of line. (For example, an app that lets a user set their home station for purposes of pushing alerts to them as they are known)  
To support this, perhaps a method like _QueryAlertsByStation(stationID)_ - maybe overload with other params (lines, svc alert types?) as well.  
To (efficiently) support something like this, we would want to be able to query our DB structure quickly for a specific station impacted by alerts (ie, with a status that is not 'NO ALERTS' or similar).  
Depending on the next parsing/transformation step after XML_Scrape table, I could see us either explicitly making a Station_table and row for every station and updating those as needed(ie, when we ingest/parse new Alerts data), or (probably better), keeping some kind of affected_stations column and indexing that.

# Data Structuring

# Parsing Techniques

...