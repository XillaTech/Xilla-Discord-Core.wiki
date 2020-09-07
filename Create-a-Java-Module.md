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

# Creating a Command
Coming soon...

# Handling Events
Coming soon...

# Discord Forms
Coming soon...