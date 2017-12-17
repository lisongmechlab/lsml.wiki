# Installing the JDK
You need to install the Oracle/Sun Java Development Kit, specifically you will need at least version 9.0.1. Sorry, but the open source ones typically don't come with JavaFX support and are thus not supported.

Earlier versions have an issue with the combination of Dagger 2's annotation processing library, the latest Eclipse and Java < 9. 

Make sure that you setup your `JAVA_HOME` environment variable and that `java` and `javac` binaries are on your `PATH`.

# Get the sources
Clone the sources, if you have a github fork substitute the address below:

> `git clone https://github.com/EmilyBjoerk/lsml.git`

# Make sure Gradle can run and build
Before getting Eclipse to be nice to us, lets make sure that Gradle can build and run.

> `./gradlew run`

If you are using Windows Command Prompt (cmd.exe), use `gradlew.bat` everywhere instead of `./gradlew`.

**If that didn't work, make sure that you:**
* Have a recent JDK installed, minimum 9.0.1
* Have set your `JAVA_HOME` variable
* Have `java` and `javac` on your `PATH`

# Setup Eclipse
You need to have at least Eclipse 4.7.2. At the time of writing [RC2 is the latest release](https://www.eclipse.org/downloads/packages/release/Oxygen/)). 

**(Required)** Go to `Window -> Preferences`, then under:
> General > Workspace 

Set the `Text file encoding` to `UTF-8`. You may want to set the new text file line delimiter to Unix, but git will auto convert for you so this is not strictly necessary. Pull requests that have files that are not UTF-8 will be refused until the files have been fixed to have the proper encoding.

**(Optional)** Under: 
> General > Editors > Text Editors 

Set your platform dictionary to `English (United Kingdom)` as LSML uses the British English and you will see angry red squiggles everywhere and will also make your pull requests go through review smoother. If you want, you can add the `eclipse/dictionary` file as a user defined dictionary to get rid of some angry red squiggles, make sure that the encoding for the dictionary is set to UTF-8.

**(Required)** Make sure that the `Buildship` plug is installed and has **at least version 2.2**. *Earlier versions don't work with Java 9.* If a too old version is installed you may have to manually install it by going to:

> Help > Install New Software > Add.. 

The enter `Buildship` as name and use the following URL `http://download.eclipse.org/buildship/updates/e47/milestones/2.x` and proceed to install the plugin. 

**Optional but useful plugins**

* EclEmma
    * Code coverage for unit tests. Should be installed by default on recent Eclipse versions.
* SpotBugs
    * User interface for dealing with static analysis results from `./gradlew check`. You can just open the results in your browser but it's not as nice. Install from: https://marketplace.eclipse.org/content/spotbugs-eclipse-plugin.
* e(fx)clipse (optional but helpful)
    * Adds extra integration to Eclipse for working with JavaFX files. Found in the market place.
* MoreUnit
    * Allows quick jumping to tests and annotates package list to quickly display which classes have tests. Found in the market place.

# Import LSML into Eclipse
Generate some of the necessary files for Eclipse to be able to run LSML:

> `./gradlew eclipse`

Make sure that it says `:eclipseJdtApt` in the output, otherwise running from Eclipse won't work.

**Open up Eclipse and do the following:**
1. `Import Project...`
2. Select `Existing Gradle Project` and browse to LSML source you just cloned
3. Select to use the Gradle wrapper (should be default).
4. Click `Finish`
5. Open project settings and make sure that:
6. "Text file encoding" is "UTF-8".
7. "New text file line delimiter" is "Unix".
8. Under `Java Code Style > Clean Up` check `Enable project specific settings` and then `Import...` the `eclipse/cleanup.xml` file.
9. Under `Java Code Style > Code Templates` check `Enable project specific settings` and then `Import...` the `eclipse/templates.xml` file.
10. Under `Java Code Style > Formatter` check `Enable project specific settings` and then `Import...` the `eclipse/formatter.xml` file.
11. Under `Java Code Style` check `Enable project specific settings` and then make sure `Parameters` has `a` as a `prefix`.
12. Under `Java Compiler > Annotation Processing` check `Enable project specific settings` and make sure `Enable annotation processing` is checked and that `Generated source directory` is set to `.apt_generated` (these should be set already by running `./gradlew eclipse` above.
13. Under `Java Build Path` on the `Source` tab under `lsml/.apt_generated` set `Ignore optional compile problems:` to `Yes` by clicking on `Toggle`. This removes a bunch of useless warnings from generated code.
14. (If you installed SpotBugs plugin) Under `SpotBugs` on `Filter files` add `findbugsExclude.xml` to `Exclude filter files`.
15. (Optional) Under `Java Editor > Save Actions` enable project specific settings and set it up to: `Format Edited Lines`, `Organize imports` and under `Additional actions` configure: `Convert control statement bodies to block`, `Convert for loops to enhanced 'for' loops`, `Add final modifier to private fields`, `Add final modifier to local variables`, `Use lambda where possible`.
# Done!
Now you should be able to in the package explorer on the left go to `src/main/java/org/lisoft/lsml/view_fx/` and right click on `LiSongMechlab.java` and select `Run as > Java Application`. If everything went well, LSML should start up. 