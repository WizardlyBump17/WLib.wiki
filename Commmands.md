# Commands

The command system is provided by the [com.wizardlybump17.wlib.command](https://github.com/WizardlyBump17/WLib/tree/main/core/src/main/java/com/wizardlybump17/wlib/command) package in the [core](https://github.com/WizardlyBump17/WLib/tree/main/core) module.
To create a command is very simple. The only things you will need is your JavaPlugin and the class where the command is in.

Firstly, we need to create the command. For organizational reasons, we will create a new class for it.
```java
public class Commands {
}
```
Yes. No need for any extends or implements.
Now we need to create a method where the command will be executed. With the method, we need to use an annotation called [@Command](https://github.com/WizardlyBump17/WLib/blob/main/core/src/main/java/com/wizardlybump17/wlib/command/Command.java), in that annotation we need to specifiy how the command must be executed using the "execution" parameter.
In the method, we MUST create 1 parameter for specify who can execute the command. The sender must implements CommandSender.
```java
public class Commands {
   
   @Command(execution = "command")
   public void command(Player sender) { //Player implements CommandSender, so he can be used here. If you want that everyone can execute the command, replace it with CommandSender
      player.sendMessage("§aHello world!");
   }
}
```
The last thing we need to do now is to create a new [CommandManager](https://github.com/WizardlyBump17/WLib/blob/main/core/src/main/java/com/wizardlybump17/wlib/command/CommandManager.java) for our plugin so the WLib can call the command. Lets put it in the onEnable method at our JavaPlugin
```java
@Override
public void onEnable() {
   new CommandManager(this /* the JavaPlugin */).register(new Commands() /* the object where the command is in */);
}
```
That's it! Also, you need to specify the command in the plugin.yml

But if we need to add command parameters? What if I want to add a child to an existent command?
Lets do this at the same time!
```java
public class Commands {
   
   @Command(execution = "command")
   public void command(Player sender) { //Player implements CommandSender, so he can be used here. If you want that everyone can execute the command, replace it with CommandSender
      sender.sendMessage("§aHello world!");
   }

   //our child
   //note that it have a permission now
   @Command(execution = "command yellow", permission = "command.hello")
   public void command(CommandSender sender) { //any CommandSender can execute it
      sender.sendMessage("§eHello world but yellow!");
   }
   
   @Command(execution = "command color <color>")
   //TODO finish
}
```