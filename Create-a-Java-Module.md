# How to create a Java Module<br>
This guide assumes you have a basic knowledge of java, and setting up projects in your preferred IDE. We run our repository on JitPack which can be used by Maven, Gradle, and more.<br><br>

# Getting started.<br>
First you need to setup the dependency so you can begin making the bot.<br>
Make sure to replace TAG with the latest version release.<br>[![](https://jitpack.io/v/XillaTech/Xilla-Discord-Core.svg)](https://jitpack.io/#XillaTech/Xilla-Discord-Core)<br><br>

Maven<br>
```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

```
	<dependency>
	    <groupId>com.github.XillaTech</groupId>
	    <artifactId>Xilla-Discord-Core</artifactId>
	    <version>TAG</version>
	</dependency>
```
<br>

Gradle<br>
```
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

```
	dependencies {
	        implementation 'com.github.XillaTech:Xilla-Discord-Core:TAG'
	}
```

# Setting up the project<br>
Once this is done, you're ready to start making the actual module.<br>
From there, you will need to make a module.json folder in the projects resource folder. This file is used to tell the core which class to use to start the module. It should look something like this.<br><br>

`{`<br>
`  "mainClass": "com.yourname.project.MainClass"`<br>
`}`<br>

Then you will need to of course make you main class and package to match the module file. Once this is done, the class should extend the JavaModule class. You then override the onEnable() and onDisable() classes. You can look at the example below for a sample of what it should look like when your complete.

Also whenever naming a working, manager, or settings file from the core. The common convention is to either do a three letter identifier, then the name of the worker/manager/settings. You can also do your project name, then the name of the worker/manager/settings. For example, if you're making a manager class to handle players for your rpg bot, you could do something like "MRP.Players" or "MyRPGBot.Players". You can only have one manager, worker, or settings per identifier. Having multiple will cause issues, so make sure yours is unique and not in use.

```
import net.xilla.discordcore.api.module.JavaModule;

public class Main extends JavaModule {
    
    public Main() {
        super("My Module", "1.0.0");
    }
    
    @Override
    public void onEnable() {
        // Do Stuff
    }
    
    @Override
    public void onDisable() {
        // Do Stuff
    }
    
}
```

# Creating a Command<br>
To make a command, there are two ways. I will go over the simplier, streamlined process as the other method is fairly complicated and in my honest opinion should not be used anymore. However, the new system is just a simplified extension of that system. Anyways, I will be going over the CommandBuilder.<br><br>

This class takes two arguments to create, or a third to enable console support. The first parameter is the module identifier used for the help command. The second, is the name of the command. From there you can add additional settings, and you must add a command executor.<br><br>

Available Methods<br>
* [Optional] setName(String name) - Can be used to change the name of the command.<br>
* [Optional] setUsage(String usage) - Show the user how to use the command.<br>
* [Optional] setModule(String module) - Change the help command identifier.<br>
* [Optional] setPermission(String permission) - Set the permission required to run the command.<br>
* [Optional] setActivators(String... activators) - Set the aliases available for the command.<br>
* [Reccomended] setDescription(String description) - Can be used to set the description of the command.<br>
* [Required] setCommandExecutor(CommandExecutor commandExecutor) - Used to set the code that will execute when the command is sent.<br>
* [Required] build() - Used to build and finalize the command, and inject it into the core.<br><br>

The <a href="https://github.com/Alontrle/TobiasLibrary/blob/master/src/main/java/com/tobiassteely/tobiasapi/command/CommandExecutor.java">CommandExecutor</a> is a interface that takes one input, a <a href="https://github.com/Alontrle/TobiasLibrary/blob/master/src/main/java/com/tobiassteely/tobiasapi/command/CommandData.java">CommandData</a> object. And it requires one output, a <a href="https://github.com/XillaTech/Xilla-Discord-Core/blob/master/src/main/java/net/xilla/discordcore/command/response/CoreCommandResponse.java">CoreCommandResponse</a>. There is more information about each if you click on their names. I am not going in depth here, however I have provided an example below. In the example I use the interface to create a lambda expression for the CommandExecutor allowing you to create the command without making a new class. You can also make a class that implements the CommandExecutor if you so desire.<br><br>

Example<br>
```java
CommandBuilder commandBuilder = new CommandBuilder("Example Module", "Test");
commandBuilder.setDescription("This is an example to show the command builder!");
commandBuilder.setActivators("test", "t");
commandBuilder.setPermission("sample.perm");
commandBuilder.setUsage("test (message)");
commandBuilder.setCommandExecutor((commandData -> {
    EmbedBuilder embedBuilder = new EmbedBuilder();
    embedBuilder.setTitle("Test Command");
    embedBuilder.setColor(DiscordAPI.getColor());
    
    StringBuilder stringBuilder = new StringBuilder();
    for(int i = 0; i < commandData.getArgs().length; i++) {
        stringBuilder.append(commandData.getArgs()[i]);
        if(i != commandData.getArgs().length - 1) {
            stringBuilder.append(" ");   
        }
    }
    
    embedBuilder.setDescription(stringBuilder);
    
    return new CoreCommandResponse(commandData).setEmbed(embedBuilder.build());
}));
commandBuilder.build();
```

# Handling Events<br>
Event Handling: https://github.com/DV8FromTheWorld/JDA/wiki/1)-Events<br>
Events : https://github.com/DV8FromTheWorld/JDA/wiki/8)-List-of-Events<br><br>

# Discord Forms<br>
Coming soon...