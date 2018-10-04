# Add and Update Records

* [Script to add and update records](https://github.com/psu-libraries/psulib_traject/blob/master/scripts/add_upd_solr_indexes) to Blackcat index runs on `blackcat01qa` server every 15 minutes.
* It processes MARC add/update extracts from Symphony. Check [Incrementals](https://github.com/psu-libraries/psulib_traject/wiki/Full-and-Incremental-Extracts-from-Symphony-to-Blackcat#incrementals-to-blackcat) from Symphony to Blackcat for more info on add/update extracts.
* Extracts on the Symphony side run every 30 minutes and are scp'd from production `Symphony` to the load directory (`/data/symphony_data/adds_updates`) on `blackcat01qa`. 
* If there are extract files in the the load directory, the script runs a traject cmd to index `only the least recent MARC file`. 
* Traject cmd runs from `/opt/psulib_traject` directory to update Blackcat index.
  ```
  bundle exec traject -s processing_thread_pool=7 -s log.file=/var/log/traject/traject.log -s log.error_file=/var/log/traject/traject_error.log -c /opt/psulib_traject/psulib_config.rb $marc_file"
  ```
* If there no extracts in the load directory, right now the script errors out because of a file not found on the ls command.
* Traject logs are located at `/var/log/traject` directory.
* The script adds a log entry to `/data/symphony_data/adds_updates/done/adds_updates.log` for each run with the name of the indexed marc file, the extract date of the file and total number of files in the load directory. This log file is rotated with logrotate.
* Indexed marc file is moved to `/data/symphony_data/adds_updates/done` and a cleanup script runs the first of every month to clean up old index files that are over 365 days old.

TODO:
*  Should the script be able process all extracts that are in `/data/symphony_data/adds_updates` directory?
*  Should not error if there are no files to process.


# Delete Records

* [Script to delete records](https://github.com/psu-libraries/psulib_traject/blob/master/scripts/delete_solr_indexes) to Blackcat index runs on `blackcat01qa` server every 15 minutes.
* It processes delete extracts from Symphony. Check [Incrementals](https://github.com/psu-libraries/psulib_traject/wiki/Full-and-Incremental-Extracts-from-Symphony-to-Blackcat#incrementals-to-blackcat) from Symphony to Blackcat for more info on delete extracts.
* Extracts on the Symphony side run every 30 minutes and are scp'd from production `Symphony` to the load directory (`/data/symphony_data/deletes`) on `blackcat01qa`. 
* If there are extract files in the the load directory, the script processes `only the least recent file`. This file includes a list of cat keys(id) to be deleted. The script runs curl commands to delete records from the index.
  ```
  /usr/bin/curl 'http://localhost:8983/solr/blacklight-core/update?commit=true' -H 'Content-type:text/xml' -d '<delete><id>$key</id></delete>'
  ```
* The script adds a log entry to `/data/symphony_data/deletes/done/deletes.log` for each run with the name of the processed deletes file, the extract date of the file and total number of files in the load directory. This log file is rotated with logrotate.
* Processed file is moved to `/data/symphony_data/deletes/done` and a cleanup script runs the first of every month to clean up old files that are over 365 days old.