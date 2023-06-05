# How to add this library.
You add this to your pom file and have to shade this library inside your plugin. 
```xml
    <repositories>
	<repository>
	  <id>jitpack.io</id>
          <url>https://jitpack.io</url>
	</repository>
    </repositories>
	
	
    <dependencies>
       <dependency>
            <groupId>com.github.broken1arrow.Utility-Library</groupId>
            <artifactId>Menu_Library</artifactId>
            <version>typeRightVersion</version>
            <scope>compile</scope>
       </dependency>
    </dependencies>
```
If you planned to use the UtilityLibrary plugin, I recommend you use this and in that case use this classes MenuHolderU, GenericMenuHolderU and HolderUtilityU. 

```xml
    <dependencies>
      <dependency>
            <groupId>com.github.broken1arrow.Utility-Library</groupId>
            <artifactId>Utility-Library</artifactId>
            <version>typeRightVersion</version>
            <scope>provided</scope>
        </dependency> 
    </dependencies>
```


### Add this in your onEnable() method

```java
	public class MenuMain extends JavaPlugin {
                private RegisterMenuAPI registerMenuAPIInstance;

		@Override
		public void onEnable() {
			// this = your main class.
			//this will not work any more in 0.28
			registerMenuAPIInstance = new RegisterClass(this); 
			//use this.
			registerMenuAPIInstance = new RegisterMenuAPI(this);
                        //If you use the UtilityLibrary plugin you can use this instead.
		        UtilityLibrary library = UtilityLibrary.getInstance();
		        registerMenuAPIInstance =  = library.getMenuApi(this);
			// own code here
		}

		@Override
		public void onDisable() {
			// own code here
		}
                public RegisterMenuAPI getRegisterMenuAPIInstance() {
			return registerMenuAPIInstance;
		}

		public static MenuMain getInstance() {
			return MenuMain.getPlugin(MenuMain.class);
		}

	}
```
### Access nbt data 
You can also add getNbtApi() to get the instance of the nbt data you can set on items or entity's (or get the nbt data).
Inside the new RegisterMenuAPI() class do you have a getter to access to methods to get metadata you has added on you item.
```java
//so this code give you access to both get and set metadata. 
//You need ether make instance if RegisterMenuAPI or of the getNbtApi() in your plugin to access CompMetadata class.
getInstance().getRegisterMenuAPIInstance().getNbtApi().getCompMetadata();
```
   

### If you want to use the check for items.
From the CheckItemsInsideInventory class. Override the messages with this 
methods (you can add this where it fits in your code).
```java
getInstance().getRegisterMenuAPIInstance().getMessages().setBlacklistMessage("This item is blacklisted");
getInstance().getRegisterMenuAPIInstance().getMessages().setDublicatedMessage("This item already exist inside the inventory");
```

### Check items added inventory
This api also contains class were you can check items player add inside the inventory.
You can also specify slots to check or all slots.
```java
final CheckItemsInsideInventory checkItemsInsideInventory = getInstance().getRegisterMenuAPIInstance().getCheckItemsInsideInventory());
// if you has blacklisted items players can't add to inventory
checkItemsInsideInventory.setBlacklistedItems(List)
// for set own slots to check
checkItemsInsideInventory.setSlotsToCheck(int...);
// or use this method
checkItemsInsideInventory.setSlotsToCheck(List);
final Map<Integer, ItemStack> map = checkItemsInsideInventory.getItemsOnSpecifiedSlots( Inventory, Player,boolean);
```