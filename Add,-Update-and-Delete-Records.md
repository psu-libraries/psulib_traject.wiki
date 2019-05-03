## Getting data out of Sirsi

Extracts on the Symphony side run every 30 minutes [needs review] and are secure copied from production `Symphony` to the load directory (`/data/symphony_data/dailies`) on `blackcat01qa` with the filename matching this pattern: `daily_addupdate_YYYYMMDD.mrc` (note that month and day are zero-padded). 

## Bringing data into BlackCat

The rake tasks in `psulib_traject` take care of indexing and deleting records programmatically via `traject`. These `traject` executions are logged with a note that it is coming from the incremental rake task in the traject log.  Indexed marc files and to-delete files are deleted upon success, if there's an error it will email (via `mail` gem).

Timing of the imports/deletes is handled via `wheneverize` settings in the psulib_traject application. Our deploy application has a task to execute the whenever settings as needed.
