I found very little documentation about this on the internet, so here's a guide to building an 1.7.10 mod using ForgeGradle, working in 2020-03-05.

## How to 1.7.10

### 1. Get a Forge src zip.
This link should take you to 1.7.10's page: https://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.7.10.html (note: 1.7.10_pre4 is *older* than 1.7.10)
### 2. Unzip it to some folder
At this point, you'd expect to be able to cd into the folder and run `./gradlew build`.
But doing that will give you the following error messsage:
```
* What went wrong:
A problem occurred configuring root project 'forge-1.7.10-10.13.4.1614-1.7.10-src'.
> Could not resolve all dependencies for configuration ':classpath'.
   > Could not resolve org.eclipse.equinox:common:[3.2.0,4.0.0).
     Required by:
         :forge-1.7.10-10.13.4.1614-1.7.10-src:unspecified > net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT > net.minecraftforge.srg2source:Srg2Source:3.2-SNAPSHOT > org.eclipse.core:jobs:3.5.300-v20130429-1813
         :forge-1.7.10-10.13.4.1614-1.7.10-src:unspecified > net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT > net.minecraftforge.srg2source:Srg2Source:3.2-SNAPSHOT > org.eclipse.core:contenttype:3.4.200-v20130326-1255
         :forge-1.7.10-10.13.4.1614-1.7.10-src:unspecified > net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT > net.minecraftforge.srg2source:Srg2Source:3.2-SNAPSHOT > org.eclipse.equinox:preferences:3.5.100-v20130422-1538
      > Failed to list versions for org.eclipse.equinox:common.
         > Unable to load Maven meta-data from http://repo1.maven.org/maven2/org/eclipse/equinox/common/maven-metadata.xml.
            > Could not GET 'http://repo1.maven.org/maven2/org/eclipse/equinox/common/maven-metadata.xml'. Received status code 501 from server: HTTPS Required
```

It turns out Maven stopped supporting HTTPS in 2020-01-15, and Gradle-2.0, which is what 1.7.10's src zip uses, is hardcoded to use HTTP. The solution?

### 3. Upgrade gradle
Gradle-2.1 and higher support HTTPS. 

The easiest way to do this is to download the forge mdk for 1.12.2, which includes Gradle 2.14. Copy the `gradle` folder, `gradlew` and `gradlew.bat` into your 1.7.10 folder.

### 4. Build!
At this point `./gradlew build` should work!

## Mixins and Eclipse
Check out the [Forge-Mixin-1_7_10 example](https://github.com/makamys/MC-Modding-notes/tree/master/examples/Forge-Mixin-1_7_10) for hints on how to get mixins working, and run the project in Eclipse.

## Troubleshooting

```
* What went wrong:
A problem occurred evaluating root project 'forge-1.7.10-10.13.4.1614-1.7.10-src'.
> Failed to apply plugin [id 'forge']
   > You must set the Minecraft Version!
      > java.lang.NullPointerException (no error message)
```

If you get this error, your Gradle version is too high. I get this error with Gradle-4.8.1. Due to API changes in Gradle 4.5, ForgeGradle 1.2 doesn't work with Gradle 4.5 and higher. To downgrade gradle, you can paste the gradle files from the 1.12.2 mdk, or run
`./gradlew wrapper --gradle-version 2.1` (or you can put whatever version you want). The latter won't work if Gradle can't run your buildscript (`build.gradle`), so either rename the buildscript temporarily while doing this, or move the gradle files to some empty folder, downgrade there, then move them back.

Apparently there's a version of ForgeGradle that supports Gradle 4.5 and higher, but I couldn't get it to work. It can be found here: https://github.com/anatawa12/ForgeGradle

----

(Source used: https://qrunch.net/@toliner/entries/XsEydENmoDjW2qY7)