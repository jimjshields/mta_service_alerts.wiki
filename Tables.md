#Tables

###xml_sweep
id (autoincrement, primary key)  
scrape_time (time scraped)  
xml_string (the entire string)  
time (from xml)  
response_code (from xml)  

###xml_scrape
id (autoincrement, primary key)  
scrape_date (date scraped, same as xml_sweep date)  
xml_id (foreign key)  

from xml:  
service_type (subway, lirr, etc.)  
line_group (e.g., 123)  
line_name (e.g., 1)  
status  
text  
status_date  
status_time  

Later, when parsing:  
affected_lines  
affected_stations  
delay_type  

