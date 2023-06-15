## Set up Commands.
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

		commandRegister.registerSubCommand(new CommandBuilder(new Builder(new MainCommand())
				.setPermission(this.getName() + ".command")
				.setPermissionMessage("you need " + this.getName() + ".command")));
	        }

		public static MenuMain getInstance() {
			return MenuMain.getPlugin(MenuMain.class);
		}

	}
```
### The subcommand class.
```java
public class MainCommand extends CommandHolder {

	public MainCommand() {
		super("test");
	}

	@Override
	public void onCommand(@Nonnull final CommandSender commandSender, @Nonnull final String s, @Nonnull final String[] strings) {

	}

	@Nullable
	@Override
	public List<String> onTabComplete(@Nonnull final CommandSender sender, @Nonnull final String commandLabel, @Nonnull final String[] cmdArg) {
		return null;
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
If you planned to use the UtilityLibrary plugin or several modules.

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