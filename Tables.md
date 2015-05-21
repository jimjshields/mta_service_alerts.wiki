#Tables

###xml_sweep
id (autoincrement, primary key)
scrape_date (date scraped)
xml_string (the entire string)

###xml_scrape
id (autoincrement, primary key)
scrape_date (date scraped, same as xml_sweep date)
xml_id (foreign key)

from xml:
time
response_code
service_type (subway, lirr, etc.)
line_group (e.g., 123)
line_name (e.g., 1)
status
text
status_date
status_time
affected_lines
affected_stations
delay_type

