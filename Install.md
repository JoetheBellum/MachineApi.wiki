To use the MachineApi(Influence), you must insert it into the build classpath.

This tutorial assumes you are using eclipse.

In the main directory(the one that has src, eclipse, gradlew), create a new folder called `libs` and put the InfluenceMod jar into it.

Launch eclipse, right click on the top Minecraft folder in the left sidebar, and go Build Path > Configure Build Path.
Then, in the libraries tab, click Add External JAR, and find the Influence JAR file.

Now, edit the build.gradle file and, under `dependencies {`, put 

    compile files("path/to/InfluenceMod.jar")
where `path/to/InfluenceMod.jar` is the **full** path to the Influence Mod jar(e.g. C:/Users/...)

You are now ready to make your mod.
