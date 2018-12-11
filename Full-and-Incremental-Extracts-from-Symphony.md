
This page is to document the process for Full and Incremental extracts processed from Symphony and how they are loaded to BlackCat Server.

# What is included in a Symphony extract for BlackCat?
Everything from Sirsi but
* Excluding shadowed records, review records but not temporary records. (Most of the temporary records are shadowed.)
* Excluding item types which should have been shadowed but the item, call or bib level were not shadowed:  
 `CARRELKEY, EBOOKREADR, EQUIP14DAY, EQUIP24FEE, EQUIP24HR, EQUIP3DAY, EQUIP4HR, EQUIP5DAY, EQUIP7DAY, ILL, LAPTOP, PALCI`
* Including "junk tags" 
  * The "dump junk tag list" is not applied when we export MARC records for the BlackCat. 
  * 59x and 9xx are both local control tags, which we may want to display (if not internal). 
    eg. 090 is not included but 541 is included. 
* Bound-with extract:  
  Selects all the call numbers which are a `bound-with child` with their `holdings information`, `title` and the `catkey of the parent` of that bound-with child. The parent's title and the parent's catkey is appended and exported as a `591` field and the parent's holding information as a `949` to the child's extracted record.  
* Holdings extract:  
  The 949 will be used for the holdings. During the export of a record, any legacy data (any 949 in the bib) will be removed and the current holdings will be put in the 949.
  

# Full Extracts
1. Full extract steps needs to happen all in one day and can't happen overnight because of `adutext` clearing out the `/sirsi/Unicorn/Database/Edit` directory. It can start anytime after `adutext` finishes it's daily run. 

1.  On the Symphony side, shut off the sirsi cron job that sends records over to Blackcat.

    ```
    #5,35 * * * * /sirsi/Psuscripts/Scripts/move_edited_records_to_blackcat >> /sirsi/Unicorn/PSULinkages/Blackcat/cron_log 2> /sirsi/Unicorn/PSULinkages/Blackcat/cron_error_log
    ```
1.  Extract all the Symphony MARC data and send it to the Blackcat server.
    ``` 
    $ scp -P1855 /prodat/Vendorfiles/ExportRecords/BlackCAT/blackcat_dump.marc sirsi@blackcat01qa.vmhost.psu.edu:/data/symphony_data
    ```
1.  _Run the full index on the Blackcat server._ **Question: Does the cron has to be started after the full index finishes?**

1.  On the Symphony side, turn on the Sirsi cron job that sends records over to Blackcat.
    ```
    #5,35 * * * * /sirsi/Psuscripts/Scripts/move_edited_records_to_blackcat >> /sirsi/Unicorn/PSULinkages/Blackcat/cron_log 2> /sirsi/Unicorn/PSULinkages/Blackcat/cron_error_log
    ```
# Incrementals
The incrementals are the add/updates and delete extracts from Symphony. The process is similar to full extract. 

TBD

* What happens if an item changes libraries? For instance, if a BOOKFLOAT item is checked into a different library, the item library changes (ie, the library changes). Since any change to the library (item library in Workflows) forces a re-index of the catalog record by putting the catalog key into `/sirsi/Unicorn/Database/Edit`, the incremental extracts will pick up records for re-indexing. 


# Translation Maps

TBD 


***

*Note: These processes will be elaborated as the process is fully tested and implemented.*
