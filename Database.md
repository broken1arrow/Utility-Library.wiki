## Set up database 

```java

	Database database = new MySQL(new MysqlPreferences.Builder("databaseName", "hostAdress", "port", "user", "password").build());
	Database database = new SQLite("database.db");
```