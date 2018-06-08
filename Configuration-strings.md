### all below files are in /res/values/

## Configure remote connection
* ActivitiesStrings.xml
   
   all the values here represent textual replacement, changing the GUI should be directly used in there, use 
   your IDE to find the exact string for the GUI

* Configuration_strings.xml

   default IP configuration - REMOTE_IP_ADDR

   remote SQL connection string for jtds - REMOTE_CONNECT_OPTIONS

   remote SQL windows auth string addon - REMOTE_CONNECTION_WINDOWS_AUTH

   filtering by DATAARAEID is enabled (boolean) - filtering_mz11_enabled

   default delay by each sync in seconds - time_to_sync_in_sec

   Debug server enabler on production mode (always running on debug) (boolean) - print_logs_on_production

   encryption_enabled (boolean) - if encryption to local sqlite database is enabled or not

   encryption_bits (integer) - the key's length in bits, must be above 0, power of 2, above 64 (criteria - AES)

* OfflineService.txt.xml (used to be parsed in text mode)

  boot_completed - preperation for "always on" service to be enabled on application, disabled mid production due 
  security issues

  rest of the activities are GUI and UX strings related to offline service events

* anko_alert_texts.xml
 
  strings here are related to UX\UI on pop up message events (mostly during MainActivity)

* localSyncCommand.xml

  Strings here are releated to local (saved on device) database column names, table name and database name
  for tables synced from remote

  LOCAL_SYNC_DATABASE_NAME - the local sync database name

  format for entry for table with suppose name X

  LOCAL_X_TABLE_NAME - the table name in the database for table X
  LOCAL_X_TABLE_VERSION (integer) - the version of the database, must be an unsigned int above 0
  LOCAL_COLUMN_X_Y - the column name for column Y in table X

* localUserDatabase.xml
  Strings here are releated to local (saved on device) database column names, table name and database name
  for user database stored on device

  USER_database_filename - the filename to store user database
  USER_DB_VERSION - the db version of the database
  the rest are column strings

  localCacheCommand.xml follow the same rules

* remoteConnection.xml
  
  configures the remote connection itself

  class_jtds_jdbc - the JDBC driver to connect with to remote database
  REMOTE_CONNECT_STRING - the prefix for aforementioned driver before SQL connect string
  the rest of the strings are either deprected or related to UI\UX for login interface

* remoteDatabase.xml
  
  configures remote database columns, table name and databases....
  
  DATAAREAID_DEVELOP - the filtering value for DATAARAEID
  DATABASE_NAME - the database to sync with
  moddate - the column name to filter by to ask when last modification row was done
  remote_RECVERSION - recversion decided by application when set
  remote_recID_len - the length of the recid done by the application

  format for table X (column Y):
  TABLE_X - the table name
  TABLE_X_DATETIME_ENABLED (boolean) - if the last modification filtering is done at all or not
  X_Y - the column Y in table X
  X_Y_TYPE - the type of column Y in table X

* settingsStrings.xml

  SQLITE_VAL_TYPE - the default sqlite column type when saved locally
  style_values - the style values that the application can learn to use, must match a value from styles.xml, 
   must input name style_entries in the matching index for UI

  pref_sync_frequency_titles - the titles of the sync frequencies, pref_sync_frequency_values - the values in 
   seconds for the sync frequency

  default_port_num - the default port number to connect to SQL instance
  default_windows_auth - default status if we should use windows auth (kerberos) to connect to remote SQL
  rest of the strings are either completely configured to Settings UI and shouldn't be changed, or are UI\UX 
  strings for the Settings menu


  

