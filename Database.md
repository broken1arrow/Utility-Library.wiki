## Set up database 
All methods you need to get or set data to database
```java
public class DatabaseManger {
	private Database database;
	private DatabaseSettings databaseSettings = DatabaseSettings.getInstance();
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
			this.mysqlPreferences = new MysqlPreferences.Builder(this.databaseSettings.getDatabaseName(), this.databaseSettings.getHostAdress(),
					this.databaseSettings.getPort(), this.databaseSettings.getDatabaseUser(),
					this.databaseSettings.getDatabasePassword()).build();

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
		return TableWrapper.of(tableName, new TableRow(new Builder("Location", "VARCHAR(64)")), instanceOfSQLite)
				.add("Something", "VARCHAR(64)")
				.add("Something1", "VARCHAR(120)")
				.add("Something2", "VARCHAR(120)");
	}
	
	public void cacheAllData() {
		List<LoadDataWrapper<CachedExempleData>> loadDataList = database.loadAll(this.getTableName(), CachedExempleData.class);
		if (loadDataList != null)
			for (LoadDataWrapper<CachedExempleData> loadData : loadDataList) {
				loadData.getDeSerializedData();

			}
	}

	private void saveAllData() {
		final CachedExempleData inventoryHolders = new CachedExempleData();
		List<DataWrapper> temp = new ArrayList<>();
		for (final Entry<String, Object> entry : inventoryHolders.serialize().entrySet()) {
			if (entry.getValue() != null) {
				temp.add(new DataWrapper(inventoryHolders, "Location", entry.getKey()));
			}
		}
		String tableName = "Example_table";
		boolean instanceOfSQLite = this.database.issQlittle();
		if (!instanceOfSQLite)
			tableName = DatabaseSettings.getInstance().getPrefixForDB() + "_" + tableName;
		this.database.saveAll(tableName, temp);
	}

	public Database setDataBaseType(Database database) {
		this.database = database;
		return this.database;
	}
	
	public void removeContainerfromDb(String value) {
		this.database.remove(this.getTableName(), "Location", value);
	}

	public void addFromDb(String value) {
		LoadDataWrapper<CachedExempleData> data = database.load(this.getTableName(), CachedExempleData.class, value);
		if (data == null) return;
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