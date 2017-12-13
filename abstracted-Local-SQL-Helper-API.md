## [Local SQL Helper](https://github.com/meitarsh/m.s-aluminium-manager-app/blob/master/src/app/src/main/java/com/example/chaosruler/msa_manager/abstraction_classes/local_SQL_Helper.kt) class  ( [local_SQL_Helper.kt](https://github.com/meitarsh/m.s-aluminium-manager-app/blob/master/src/app/src/main/java/com/example/chaosruler/msa_manager/abstraction_classes/local_SQL_Helper.kt))

This class is an abstraction of ANY local SQLite database driver

# Requirements

### Constructor: (context: Context, DATABASE_NAME: String, null, version: Int,TABLE_NAME:String) 
     context is the Application Context object that is represented by Activity.baseContext, is needed to access the strings resources
     DATABASE_NAME is the file name (NOT PATH!) that the database will be written into
     version is the database version, every db upgrade we should increase it by 1
     TABLE_NAME is the table name of our database

after calling the Constructor, we MUST call the following function to complete database initation

### init_vector_of_variables(vector:Vector<String>)
  vector: a vector that has ALL the table columns variables (without their datatype) written in pure string format
  e.g : [ {"_id"},{"name"},{"last_name"},{"job"} ]

init_vector_of_variables(vector:Vector<String>) calls OnCreate(db:SQLiteDatabase) by itself using the virtual call

### therefore we should implement OnCreate, therefore it is an abstract function

our implitation of OnCreate(db:SQLiteDatabase) should do the following:
create a HashMap object that its keys corresponds to the variable name on our database (e.g "_id") and the value corresponds to the variable type (e.g " INTEGER PRIMARY KEY AUTOINCREMENT") in SQLite language
that HashMap has to be sent to createDB(db,HashMap) function

upon implentation of the following, you have a fully functional SQLite driver

# API calls

## dropDB(db:SQLiteDatabase?)
   `if db is not null, it will drop the entire database, considered a safe call because it checks if database exists before attempting to delete it, doesn't return anything`

## clearDB()

   ` a similar call to previous function (deletes all rows on our database), doesn't check if DB exists - should be used with care, doesn't return anything`

## createDB(db:SQLiteDatabase,variables: HashMap<String,String>)
  `a function responsible for creating a create statement based on initated vector of variables (created with`
`init_vector_of_variables(vector:Vector<String>) ) and the matching variables that exists on the variables HashMap, the key has to match the variable name, the value has to match the variable SQLite type (COMPLETE) as it should've been called on the CREATE TABLE statement, function also executes the create table statement, considered a safe call (won't create DB if it already exists), returns nothin`g

## protected fun createDB(db: SQLiteDatabase ,variables: HashMap<String,String>, foregin:HashMap<String,String>)
  ` function is similar to previous statement, but adds relation database support, foregin is a HashMap that conists of keys that are variables that are foreign keys, the corresponding database and value reference must be passed as foreign value per variable name as the key`

##  public fun get_db():Vector<HashMap<String,String>>
  `a function that returns the entire database in a format of Vector of HashMap, the vector is a vector of all the possible rows in the database, whilist the HashMap represents the columns , function is called within thread but is BLOCKED! meaning that it shouldn't be called from within UI thread, it might hang.`

## protected fun add_data(variables: Vector<HashMap<String,String>>):Boolean
    `adds all the variables with each matching key in the hashmap as the database variable name and the value to be the exact SQLite INSERT query value representation (e.g strings should be wrapped with ''s or ""s), returns true only if ALL of the vector was inserted to the database was  or if vector was empty `

## protected fun add_single_data(db:SQLiteDatabase,items:HashMap<String,String>):Boolean
   `similar call to previous function, but for only a similar element, and also requires a database repsentation`
    `essentially, previous function calls this function for every vector object, upon success insertion returns true, otherwise returns false`

## protected fun remove_from_db( where_clause:String,  equal_to: Array<String>) :Boolean
  ` removes ALL matching database criteria where variable name inserted in where_clause is equal to any of the equal_to parameters (an array), if at least one matches, matching row will be removed from database, returns true if something was removed, false otherwise`

## protected fun remove_from_db( where_clause:Array<String>,  equal_to: Array<String>) :Boolean
  `similar call to previous function, this one has multiple WHERE statements that are linked with AND logical link (meaning that every where_clause variable name has to match at least one variable on the array of the equal_to parameter)`

## protected fun update_data(where_clause: String, equal_to: Array<String>, update_to: HashMap<String,String>):Boolean
  `a call to update each row that has the variable name matching the where_clause parameter and the variable value matching at least one entry in the equal_to array , update_to is a HashMap of what variable names (Hashmap key) should be updated to what variable value (Hashmap value), returns true if at least one row was affected`

## protected fun update_data(where_clause: Array<String>, equal_to: Array<String>, update_to: HashMap<String,String>):Boolean
  ` a similar call to previous call, but the where_clause is an array of multiple variable names, and all of them are linked with the AND logical link`

## fun get_rows(map:HashMap<String,String>):Vector<HashMap<String,String>>
   `essientily gets all the database rows in a similar manner to getdb() only it is filtered that it has to match EVERY variable name (Hashmap key) to match a variable value (Hashmap value), linked with AND parameter, function call is Threadded by is blocked again, so call should be from thread`


## protected fun get_db(sort_by_value:String,isAscending:Boolean):Vector<HashMap<String,String>>
  `similar call to getdb() [again being Threadded but blocked], that returns the data sorted by variable name and should be sorted in ascending manner of isAscending is true, otherwise it will be sorted in descending manner`

`## public fun replace(map:HashMap<String,String>):Boolean`
  `an experimental substitude to update()`


Generally:
  all functions that returns the database data (be it sorted or filtered) should be called from a THREAD
  to ensure that UI is not blocked.




     