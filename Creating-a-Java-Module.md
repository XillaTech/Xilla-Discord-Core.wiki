# How to create a Java Module<br>
This guide assumes you have a basic knowledge of java, and setting up projects in your preferred IDE. We run our repository on JitPack which can be used by Maven, Gradle, and more.<br><br>

# Getting started.<br>
First you need to setup the dependency so you can begin making the bot.<br>
Make sure to replace TAG with the latest version release.[![](https://jitpack.io/v/XillaTech/Xilla-Discord-Core.svg)](https://jitpack.io/#XillaTech/Xilla-Discord-Core)<br><br>

Maven<br>
`	<repositories>`
`		<repository>`<br>
`		    <id>jitpack.io</id>`<br>
`		    <url>https://jitpack.io</url>`<br>
`		</repository>`<br>
`	</repositories>`<br><br>
`	<dependency>`<br>
`	    <groupId>com.github.XillaTech</groupId>`<br>
`	    <artifactId>Xilla-Discord-Core</artifactId>`<br>
`	    <version>TAG</version>`<br>
`	</dependency>`<br><br>

Gradle<br>
`	allprojects {`<br>
`		repositories {`<br>
`			...`<br>
`			maven { url 'https://jitpack.io' }`<br>
`		}`<br>
`	}`<br><br>
`	dependencies {`<br>
`	        implementation 'com.github.XillaTech:Xilla-Discord-Core:TAG'`<br>
`	}`<br><br>

Once this is done, you're ready to start making the actual module.<br>