# Requirements to add a new table to sync table

## Build an object representing that table row

build a new object in dataclass_for_SQL_representation package
that class has to extend table_dataclass from abstraction_classes package

add as a class variable every variable as String, write those variables in localSyncDatabase.xml

implement constructor to get a context input , implement init{} function to load aforementioned strings from localSyncDatabase.xml into their matching variables, initatize a toString function that identifies that datatype and implement a copy constructor as fun copy() : <ClassTypeName>

## Build a Local SQL helper representing the object
Extend class Local_SQL_Helper

Write remote table variable names and types in localSyncDatabase.xml, you can also use the previous step strings as long as they are a perfect match initaize a class datatype representing each row from aforementioned strings.xml that has to do with your table as a String datatype, add a User variable to that table as well

add all those variables into a vector on init{} and send that function to init_vector_of_variables(Vector<String>)

implement onCreate : create a HashMap that each key is a variable on your table and each value is its SQLite represention data type (and if needed, create a foreign key HashMap with each key represneting the foreign key variable name from your database and its value will be at the format of <foriegn_table>(<foriegn_table_matching_variable_name>)

send it to createDB(db,type_HashMap) or createDB(db,type_HashMap,foriegn_HashMap) (if needed)

implement syncDB as a function to grab server vector of HashMap and parse it into your SQLite database using the API calls of SQLiteDatabase along with get_local_db which will reparse the stringified manner of HashMap<String,String> into your vectorized object of the table dataobject that you created at step 1

Implement server_data_to_vector as a remote_SQL_helper usage of a the table query, reparse it into your vectorized object of your table dataobject that you created at step 1

re-implement local_SQL_helper functions by usage of reparse usage of your local data object
add <dataobject> ()
get <dataobject> by <dataobject> ()
check if <dataobject> exists ()
insert <dataobject> to db()
update <dataobject> to db()
remove <dataobject> to db()

## Remote SQL Helper

reinit remote_SQL_helper of your class type with strings representign your table from step 1, along with matching init{} from step 1 to init_variables(context) at this class

implement make_type_map() making a HashMap of the database with key being variable names, and value being value type

implement push_update() tha gets that object and sends it to MSSQL using the remote_SQL_helper 

## make sure your database is updated!
   add your local SQL representatoin at global_variables_dataclass and add it to init_dbs() on global_variables_dataclass

add a representation at offline_data_service as a private datatype, on init_cache() at offline_data_service make sure you init that database sending context into the constructor

add a syncing function call of your class to db_syn_func_without_mark() at offline_mode_service

## F.I.N