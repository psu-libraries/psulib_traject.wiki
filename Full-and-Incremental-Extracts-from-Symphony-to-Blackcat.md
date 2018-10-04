
This page is to document the process for Full and Incremental extracts taken from Symphony and how they are loaded to Blackcat Server. 

# What is included in a Symphony extract for Blackcat?
TBD

# Full Extracts to Blackcat
The process for a full extract to Blackcat will be as follows:

1. These steps needs to happen all in one day and can't happen overnight because of adutext clearing out the `/sirsi/Unicorn/Database/Edit` directory. It can start anytime after adutext finishes it's daily run. 

1.  On the Symphony side, shut off the sirsi cron job that sends records over to Blackcat.

    ```
    #5,35 * * * * /sirsi/Psuscripts/Scripts/move_edited_records_to_blackcat >> /sirsi/Unicorn/PSULinkages/Blackcat/cron_log 2> /sirsi/Unicorn/PSULinkages/Blackcat/cron_error_log
    ```
1.  Extract all the Symphony MARC data and send it to the Blackcat server.
    ``` 
    $ selcatalog -oC > /sirsi/MXK/all_catkeys

    $ perl /prodat/Vendorfiles/ExportRecords/BlackCAT/BlackCAT_extract_on_demand.pl /sirsi/MXK/all_catkeys /prodat/Vendorfiles/ExportRecords/BlackCAT/blackcat_dump.marc /prodat/Vendorfiles/ExportRecords/BlackCAT/blackcat_dump.deletes 20180926 /prodat/Vendorfiles/ExportRecords/BlackCAT/blackcat_dump.log

    $ scp -P1855 /prodat/Vendorfiles/ExportRecords/BlackCAT/blackcat_dump.marc sirsi@blackcat01qa.vmhost.psu.edu:/data/symphony_data

    ```
1.  Run the full index on the Blackcat server.

1.  On the Symphony side, turn on the Sirsi cron job that sends records over to Blackcat.
    ```
    #5,35 * * * * /sirsi/Psuscripts/Scripts/move_edited_records_to_blackcat >> /sirsi/Unicorn/PSULinkages/Blackcat/cron_log 2> /sirsi/Unicorn/PSULinkages/Blackcat/cron_error_log
    ```
# Incrementals to Blackcat

TBD

* What happens if an item changes libraries? For instance, if a BOOKFLOAT item is checked into a different library, the item library changes (ie, the library changes). Since any change to the library (item library in Workflows) forces a re-index of the catalog record by putting the catalog key into `/sirsi/Unicorn/Database/Edit`, the incremental extracts will pick up records for re-indexing. 


***

*Note: These processes will be elaborated as the process is fully tested and implemented.*
