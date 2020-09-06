# How to create a Java Module<br>
This guide assumes you have a basic knowledge of java, and setting up projects in your preferred IDE. We run our repository on JitPack which can be used by Maven, Gradle, and more.<br><br>

# Getting started.<br>
First you need to setup the dependency so you can begin making the bot.<br>
Make sure to replace TAG with the latest version release.[![](https://jitpack.io/v/XillaTech/Xilla-Discord-Core.svg)](https://jitpack.io/#XillaTech/Xilla-Discord-Core)<br><br>

Maven<br>
`	<repositories>`
`		<repository>`
`		    <id>jitpack.io</id>`
`		    <url>https://jitpack.io</url>`
`		</repository>`
`	</repositories>`<br>
`	<dependency>`
`	    <groupId>com.github.XillaTech</groupId>`
`	    <artifactId>Xilla-Discord-Core</artifactId>`
`	    <version>TAG</version>`
`	</dependency>`<br>

Gradle<br>
`	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}`<br>
`	dependencies {
	        implementation 'com.github.XillaTech:Xilla-Discord-Core:TAG'
	}`<br>

Once this is done, you're ready to start making the actual module.<br>