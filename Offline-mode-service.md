## [Offline mode](https://github.com/meitarsh/m.s-aluminium-manager-app/blob/master/src/app/src/main/java/com/example/chaosruler/msa_manager/services/offline_mode_service.kt) service ([offline_mode_service.kt](https://github.com/meitarsh/m.s-aluminium-manager-app/blob/master/src/app/src/main/java/com/example/chaosruler/msa_manager/services/offline_mode_service.kt))

This service does the following : upon configuration from within the settings [SharedPreferences](https://github.com/meitarsh/m.s-aluminium-manager-app/blob/master/src/app/src/main/res/values/SharedPrefKeys.xml) update it decides what the sync time will be and automaticily syncs at the requested time interval, it may also give the option of manual sync call, all the calls are threadded

# Requirements

## private fun init_cache(context: Context, intent: Intent)
`  called internally, should be called on service start, upon call it initates the database values and syncing status and starts the sync thread automaticily! (if configured), a refreshed context is important for data valadity, intent is sent to report to the activity when syncing is done`

## private fun mark_done(context: Context,intent: Intent)
    `marks that syncing is done`

## private fun grab_time(context: Context)
  ` gets the time from configuration settings sharedprefrences`

## private fun init_remote_databases(context: Context)
  ` initates all the databases that has to do with remote SQL connection (MSSQL) object reprentation`

## private fun start_trd()
  ` starts the syncing thread, unless time is set to 0 (meaning no syncing in sharedpreferences)`

## fun push_add_command(db: String, table: String, vector: Vector<String>, map: HashMap<String, String>):String
## fun push_update_command(db: String, table: String, where_clause: String, compare_to: Array<String>, type: String, update_to: HashMap<String, String>):String
## fun push_remove_command(db: String, table: String, where_clause: String, compare_to: Array<String>, type: String):String
## public fun general_push_command(command:String, username:String):String
   `pushes an data modify query matching the remote_SQL_connection criteria to the offline mode service, which will be done within syncing time or if there is no syncing time set - it is done immediately, returns a string to be printed in a Toast as a UI experience flag`

## private fun get_DB_string(): String
   `gets all the pushed commands that weren't executed or were failed on execution`

## fun try_to_run_command()
   ` first attempts to run all the commands that were pushed than attempts to sync database (if configured to do so)`

## private fun build_small_notification(string: String)
   `builds a small report notification to the UI`

## private fun sync_local(context: Context,intent: Intent)
  ` threaded function to sync all local databases with remote, reports when done on intent`

## public fun sync_local()

    `similar to previous function, only not reporting when done`

##  public fun db_sync_func(context: Context,intent: Intent)
`    not threaded function to do the same call as previous function, reports on intent when done`

## private fun db_sync_func_without_mark()

    `similar to previous function, no mark done to intent to report when done`




