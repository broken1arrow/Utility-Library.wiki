## main class.
Example setup for the main class.

```java
	public class MenuMain extends JavaPlugin {
                private CommandRegister commandRegister;

		@Override
		public void onEnable() {
			// this = your main class.

                       commandRegister = new CommandRegister();
			// own code here
		}

		@Override
		public void onDisable() {
			// own code here
		}
                public CommandRegister getCommandRegister() {
			return registerMenuAPIInstance;
		}

	        public void registerCommands() {
		commandRegister.registerMainCommand(this.getName(), "plugin");

		commandRegister.registerSubCommand(new CommandBuilder(new Builder(CommanClass)
				.setPermission(this.getName() + ".command")
				.setPermissionMessage("you need " + this.getName() + ".command")));
	        }

		public static MenuMain getInstance() {
			return MenuMain.getPlugin(MenuMain.class);
		}

	}
```
## module import.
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
            <artifactId>Commands</artifactId>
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
```

```