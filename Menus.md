# How to use this library.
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
                        // menu instance. 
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
# Exempel menus
### Make simple onepage menu

```java

public class MainMenu extends MenuHolder {

        private final MenuButton examplebutton;
        private final MenuButton examplebutton1;
        private final MenuButton examplebutton2;
	private int timer;

                public MainMenu() {
                super();

		setMenuSize(45);
		setTitle("menu titel");
		setAnimateTitle(1, () -> {
			boolean b = timer <= 50;
			String title = "current number " + timer;
			timer++;
			if (!b)
				cancelAnimateTitle();
			return title;
		});

		examplebutton = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here, when clicking on item.
			}

			@Override
			public ItemStack getItem() {

				//Item you want this button return.
				return null;
			}
		};

		examplebutton1 = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here when clicking on item.
			}

			@Override
			public ItemStack getItem() {
				//Item you want this button return.
				return null;
			}
		};

		examplebutton2 = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here, when clicking on item.
			}

			@Override
			public ItemStack getItem() {
				//Item you want this button return.
				return null;
			}
		};
	}

	@Override
	public MenuButton getButtonAt(int slot) {

		if (slot == 1)
			return examplebutton;
		if (slot == 5)
			return examplebutton1;
		if (slot == 7)
			return examplebutton2;

		return null;
	}
}
```
### Make several pages menu
You can also use `GenericMenuHolder<Class> or HolderUtility<Class>` for paged menu and if you use the UtilityLibrary plugin, you should use those classes MenuHolderU, GenericMenuHolderU and HolderUtilityU. 

```java
public class PagedMenu extends MenuHolder {

	private final MenuButton removeAllPlayers;
	private final MenuButton addPlayers;
	private final MenuButton backButton;
	private final MenuButton forward;
	private final MenuButton previous;
	private final MenuButton listOfFillObjects;
	private final MenuButton previousAndForward;


	public PagedMenu(Player player) {
		super(new ArrayList<>(Bukkit.getOnlinePlayers()));
		setMenuSize(45);
		setTitle(()-> "players in party page:" + (getPageNumber() + 1) + "/ " + getRequiredPages());
		// Witch slot you want to fill with items in.
		setFillSpace("0-35");
		// add this if you want players add or remove items from slots you set with setFillSpace().
		//setSlotsYouCanAddItems();

		removeAllPlayers = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				// do something here

			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};

		addPlayers = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				// do something here
				//Two options to update, either all buttons or only this button.
				updateButton(this);
				updateButtons();
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		// Open menu befor this.
		backButton = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//example code to run.
				//new MainGuiMenu().menuOpen(player);
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		previousAndForward = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				if (click.isLeftClick()) {
					previousPage();
				} else {
					nextPage();
				}

			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		previous = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				if (click.isLeftClick()) {
					previousPage();
				}

			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		forward = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				if (click.isLeftClick()) {
					nextPage();
				}
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};

		listOfFillObjects = new MenuButton() {

			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {

				if (object instanceof UUID) {

					// your code here
				}


			}

			@Override
			public ItemStack getItem() {
				return null;
			}

			@Override
			public ItemStack getItem(Object object) {

				if (object instanceof Player) {
					return CreateItemStack.of(SkullCreator.itemFromUuid((( Player) object).getUniqueId()),
							String.valueOf(object),new ArrayList<>()).makeItemStack();
				}
				return null;
			}

		};

	}

	@Override
	public MenuButton getFillButtonAt(Object o) {
		return listOfFillObjects;
	}

	@Override
	public MenuButton getButtonAt(int slot) {

			if (slot == 36)
			return removeAllPlayers;
		if (slot == 37)
			return addPlayers;
		if (slot == 38)
			return forward;
		if (slot == 35)
			return previous;
		if (slot == 44)
			return backButton;

		return null;
	}
}
```
### Make menu with buttons some update when have it open.
Option to update buttons while the menu is open, works on both with fill buttons and without. This example demonstrate in 
with fill buttons menu, but it is works same way without fill buttons is used. 
```java

public class MenuUpdateTime extends MenuHolder {

	private final MenuButton examplebutton;
	private final MenuButton examplebutton1;
	private final MenuButton exampleFillSlots;
	private final MenuButton forward;
	private final MenuButton previous;

	public MenuUpdateTime() {
		super(new ArrayList<>(Bukkit.getOnlinePlayers()));
		// Witch slot you want to fill with items in.
		setFillSpace("9-27");
		setMenuSize(45);
		setTitle("menu titel");
		setUpdateTime(5);

		examplebutton = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here, when clicking on item.
			}

			@Override
			public ItemStack getItem() {

				//Item you want this button return.
				return new ItemStack(Material.BLAZE_POWDER);
			}
		};

		examplebutton1 = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {
				//stuff you want to execute here when clicking on item.
			}

			@Override
			public ItemStack getItem() {
				//Item you want this button return.
				return null;
			}
		};

		exampleFillSlots = new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory menu, ClickType click, ItemStack clickedItem, Object object) {

			}

			@Override
			public long setUpdateTime() {
				return 2;
			}

			@Override
			public boolean shouldUpdateButtons() {
				return true;
			}

			@Override
			public ItemStack getItem(Object object) {
				if (object instanceof Player) {
					LocalDateTime myObj = LocalDateTime.now();
					ItemStack itemStack = CreateItemStack.of(SkullCreator.itemFromUuid(((Player) object).getUniqueId()),
							String.valueOf(object), new ArrayList<>()).makeItemStack();
					DateTimeFormatter myFormatObj = DateTimeFormatter.ofPattern("HH:mm:ss");
					String formattedDate = myObj.format(myFormatObj);
					ItemMeta meta = itemStack.getItemMeta();
					meta.setDisplayName(object + " " + formattedDate);
					itemStack.setItemMeta(meta);
					return itemStack;
				}
				return null;
			}

			@Override
			public ItemStack getItem() {
				return null;
			}
		};
		previous = new MenuButton() {
			@Override
			public void onClickInsideMenu(final Player player, final Inventory menu, final ClickType click, final ItemStack clickedItem, final Object object) {

				if (click.isLeftClick()) {
					previousPage();
				}

			}

			@Override
			public ItemStack getItem() {
				return new ItemStack(Material.ARROW);
			}
		};
		forward = new MenuButton() {
			@Override
			public void onClickInsideMenu(final Player player, final Inventory menu, final ClickType click, final ItemStack clickedItem, final Object object) {
				if (click.isLeftClick()) {
					nextPage();
				}
			}

			@Override
			public ItemStack getItem() {
				return new ItemStack(Material.ARROW);
			}
		};
	}

	@Override
	public MenuButton getFillButtonAt(Object o) {
		return exampleFillSlots;
	}

	@Override
	public MenuButton getButtonAt(int slot) {

		if (slot == 1)
			return examplebutton;
		if (slot == 5)
			return examplebutton1;
		if (slot == 42)
			return forward;
		if (slot == 38)
			return previous;
		return null;
	}
}

```

