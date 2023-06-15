## Set up database 
To set up the database, you can use HikariCP if you're saving data to MySQL. Make sure to add the required library to your plugin. The following methods allow you to get or set data to the database.

### Save data
These methods do you use to save data to the database.
```java
	private void saveAllData() {
		final CachedExempleData exempleData = new CachedExempleData();
		List<DataWrapper> temp = new ArrayList<>();
		for (final Entry<UUID, CachedExempleData> entry : exempleData.getCache().entrySet()) {
			if (entry.getValue() != null) {
				temp.add(new DataWrapper(entry.getValue(), "Location", entry.getKey()));
			}
		}
		this.database.saveAll(getTableName(), temp);
	}

	private void saveData(CachedExempleData exempleData, String primaryValue) {
		this.database.save(getTableName(), new DataWrapper(exempleData, "Location", primaryValue));
	}

	public String getTableName() {
		String containerTableName = "Example_table";
		boolean instanceOfSQLite = this.database.issQlittle();
		if (!instanceOfSQLite)
			containerTableName = DatabaseSettings.getInstance().getPrefixForDB() + "_" + containerTableName;
		return containerTableName;
	}
```
### Load data
These methods allow you to load one or several objects from the database.
```java
	public void cacheAllData() {
		final CachedExempleData exempleData = new CachedExempleData();
		List<LoadDataWrapper<CachedExempleData>> loadDataList = database.loadAll(this.getTableName(), CachedExempleData.class);
		if (loadDataList != null)
			for (LoadDataWrapper<CachedExempleData> loadData : loadDataList) {
				exempleData.getCache().put((UUID) loadData.getPrimaryValue(),loadData.getDeSerializedData());
		
			}
	}

	public void addFromDb(String value) {
		final CachedExempleData exempleData = new CachedExempleData();
		LoadDataWrapper<CachedExempleData> data = database.load(this.getTableName(), CachedExempleData.class, value);
		if (data == null) return;
		data.getDeSerializedData();
		exempleData.getCache().put((UUID) data.getPrimaryValue(),data.getDeSerializedData());

	}

	public String getTableName() {
		String containerTableName = "Example_table";
		boolean instanceOfSQLite = this.database.issQlittle();
		if (!instanceOfSQLite)
			containerTableName = DatabaseSettings.getInstance().getPrefixForDB() + "_" + containerTableName;
		return containerTableName;
	}
```
### Set table/tables and database type

These methods allow you to set the database type and cache the tables you created.
```java

	public void setDataBase() {
		if (this.databaseSettings.getDatabaseType().equalsIgnoreCase("SQLITE")) {
			final String pathForSqLittle = this.databaseSettings.getPathForSqLittle();
			database = new SQLite(PluginUtility.getInstance().getDataFolder() + "/" + (pathForSqLittle.equals("Default") ? "database.db" : pathForSqLittle));

		} else if (this.databaseSettings.getDatabaseType().equalsIgnoreCase("MYSQL")) {
			this.mysqlPreferences = new MysqlPreferences.Builder(this.databaseSettings.getDatabaseName(),
					this.databaseSettings.getHostAdress(), this.databaseSettings.getPort(),
					this.databaseSettings.getDatabaseUser(), this.databaseSettings.getDatabasePassword()).build();

			database = new MySQL(this.mysqlPreferences);
		} else {
			// Log if could not find the database.
			//getLogger().log(Level.WARNING, "This Database type " + this.databaseSettings.getDatabaseType() + " you has chose do not exist.");
		}
	}

	public void setSQlCommands() {
		if (database != null) {
			String tableName = "Example_table";
			boolean instanceOfSQLite = database instanceof SQLite;
			if (!instanceOfSQLite)
				tableName = this.databaseSettings.getPrefixForDB() + "_" + tableName;
			database.addTable(getRows(tableName, instanceOfSQLite));
		}
	}

	public TableWrapper getRows(String tableName, boolean instanceOfSQLite) {
		return TableWrapper.of(tableName, new TableRow.Builder("Location", "VARCHAR(64)").build(), instanceOfSQLite)
				.add("Something", "VARCHAR(64)")
				.add("Something1", "VARCHAR(120)")
				.add("Something2", "VARCHAR(120)");
	}
```
### Example class

Here's an example implementation of a class that handles the save and load logic for your data.
```java
public class DatabaseManger {
	private Database database;
	private final DatabaseSettings databaseSettings = DatabaseSettings.getInstance();
	private MysqlPreferences mysqlPreferences;

	public DatabaseManger() {
		setDataBase();
		setSQlCommands();
	}

	public void setDataBase() {
		if (this.databaseSettings.getDatabaseType().equalsIgnoreCase("SQLITE")) {
			final String pathForSqLittle = this.databaseSettings.getPathForSqLittle();
			database = new SQLite(PluginUtility.getInstance().getDataFolder() + "/" + (pathForSqLittle.equals("Default") ? "database.db" : pathForSqLittle));

		} else if (this.databaseSettings.getDatabaseType().equalsIgnoreCase("MYSQL")) {
			this.mysqlPreferences = new MysqlPreferences.Builder(this.databaseSettings.getDatabaseName(),
					this.databaseSettings.getHostAdress(), this.databaseSettings.getPort(),
					this.databaseSettings.getDatabaseUser(), this.databaseSettings.getDatabasePassword()).build();

			database = new MySQL(this.mysqlPreferences);
		} else {
			// Log if could not find the database.
			//getLogger().log(Level.WARNING, "This Database type " + this.databaseSettings.getDatabaseType() + " you has chose do not exist.");
		}
	}

	public void setSQlCommands() {
		if (database != null) {
			String tableName = "Example_table";
			boolean instanceOfSQLite = database instanceof SQLite;
			if (!instanceOfSQLite)
				tableName = this.databaseSettings.getPrefixForDB() + "_" + tableName;
			database.addTable(getRows(tableName, instanceOfSQLite));
		}
	}

	public TableWrapper getRows(String tableName, boolean instanceOfSQLite) {
		return TableWrapper.of(tableName, new TableRow.Builder("Location", "VARCHAR(64)").build(), instanceOfSQLite)
				.add("Something", "VARCHAR(64)")
				.add("Something1", "VARCHAR(120)")
				.add("Something2", "VARCHAR(120)");
	}

	private void saveAllData() {
		final CachedExempleData exempleData = new CachedExempleData();
		List<DataWrapper> temp = new ArrayList<>();
		for (final Entry<UUID, CachedExempleData> entry : exempleData.getCache().entrySet()) {
			if (entry.getValue() != null) {
				temp.add(new DataWrapper(entry.getValue(), "Location", entry.getKey()));
			}
		}
		this.database.saveAll(getTableName(), temp);
	}

	private void saveData(CachedExempleData exempleData, String primaryValue) {
		this.database.save(getTableName(), new DataWrapper(exempleData, "Location", primaryValue));
	}

	public Database setDataBaseType(Database database) {
		this.database = database;
		return this.database;
	}

	public void removeContainerfromDb(String value) {
		this.database.remove(this.getTableName(), "Location", value);
	}

	public void cacheAllData() {
		final CachedExempleData exempleData = new CachedExempleData();
		List<LoadDataWrapper<CachedExempleData>> loadDataList = database.loadAll(this.getTableName(), CachedExempleData.class);
		if (loadDataList != null)
			for (LoadDataWrapper<CachedExempleData> loadData : loadDataList) {
				exempleData.getCache().put((UUID) loadData.getPrimaryValue(), loadData.getDeSerializedData());

			}
	}

	public void addFromDb(String value) {
		final CachedExempleData exempleData = new CachedExempleData();
		LoadDataWrapper<CachedExempleData> data = database.load(this.getTableName(), CachedExempleData.class, value);
		if (data == null) return;
		data.getDeSerializedData();
		exempleData.getCache().put((UUID) data.getPrimaryValue(), data.getDeSerializedData());

	}

	public String getTableName() {
		String containerTableName = "Example_table";
		boolean instanceOfSQLite = this.database.issQlittle();
		if (!instanceOfSQLite)
			containerTableName = DatabaseSettings.getInstance().getPrefixForDB() + "_" + containerTableName;
		return containerTableName;
	}
}
```
Example cache
```java
public class CachedExempleData implements ConfigurationSerializable {

	private String something = "testData";
	private String something1 = "testData_87";
	private String something2 = "testData_757";


	@Nonnull
	@Override
	public Map<String, Object> serialize() {
		Map<String, Object> map = new HashMap<>();
		map.put("Something", something);
		map.put("Something1", something1);
		map.put("Something2", something2);
		return map;
	}
}
```