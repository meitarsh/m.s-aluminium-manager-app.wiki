
[Local SQL Helper - abstraction that has to be done per LOCAL database on the API](https://github.com/meitarsh/m.s-aluminium-manager-app/wiki/abstracted-Local-SQL-Helper-API)

[Remote SQL object - abstraction that has to be done per REMOTE database on the API, also includes the remote
SQL connection object,acting as a service..](https://github.com/meitarsh/m.s-aluminium-manager-app/wiki/abstracted-remote-database-helper)

[Offline mode service, responsible for syncing with local and remote database](https://github.com/meitarsh/m.s-aluminium-manager-app/wiki/Offline-mode-service)


**The offline mode service needs the cache command database implentation (cache_server_commands.kt, cache_command.kt) in order to save remote SQL commands on the local database in case execution can't be done**



``Application is written on the API by implenting the client's database as both LOCAL and REMOTE database classes, on along with Users database for login username/password memory``



[Implementing a new table guide](https://github.com/meitarsh/m.s-aluminium-manager-app/wiki/Adding-new-table)

[Configurating the application via Android resource files!](https://github.com/meitarsh/m.s-aluminium-manager-app/wiki/String-files)