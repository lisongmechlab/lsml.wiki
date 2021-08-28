# Installing the JDK
Java 9 introduced modular java (project jigsay) and after Java 9 the JavaFX libraries were removed from the JDK. For your own sanity, install and use JDK8 for now. There's a [bug to upgrade LSML to Java 9+](https://github.com/EmilyBjoerk/lsml/issues/714) however it requires a LOT of work to replace the XStream library that isn't possible to modularise AFAICT. 

# Getting the source and loading into IDE
Clone the sources and use IntelliJ (community edition is fine) and import the LSML root as a gradle project.

# Running from Gradle
Before starting to develop, check that gradle can run the project. On a linux (WSL) terminal run:

> `./gradlew run`

If you are using Windows Command Prompt (cmd.exe), use `gradlew.bat` instead of `./gradlew`.

**If that didn't work, make sure that you:**
* Have a recent JDK8 installed, minimum 8u301
* Have set your `JAVA_HOME` variable
* Have `java` and `javac` on your `PATH`

# Setup IntelliJ
Go through your editor settings and make sure that file and terminal encoding is set to UTF-8 for everything. Pull requests with the wrong encoding will be rejected.

Set your spellchecker to British English instead of US English.