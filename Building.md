Clone the sources:
`git clone`

Make sure that you can build and run via Gradle:

`./gradlew run` or `gradlew.bat` if you're using Windows CMD.

If that didn't work, make sure that you:
* Have a recent JDK installed (9.0.1 or later due to incompatibility with Dagger2, APT and Eclipse)
* Have setup your `JAVA_HOME` variable
* Have `java` and `javac` on your `PATH`

Then create some necessary eclipse project files with 

`./gradlew eclipse`

Make sure that it says `:eclipseJdtApt` in the output, otherwise running from eclipse won't work.

Install Eclipse Oxygen (september release) or later and add the following plugins:
* EclEmma (Should be bundled with Eclipse now-a-days) 
* FindBugs (Update site: http://findbugs.cs.umd.edu/eclipse)
* Buildship 2.2 or later because Java 9 support (http://download.eclipse.org/buildship/updates/e47/milestones/2.x)


* e(fx)clipse (optional but helpful)
* MoreUnit 

Open up Eclipse and do the following:
1. `Import Project...`
2. Select `Existing Gradle Project` and browse to LSML source you just cloned.
3. Select to use the Gradle wrapper (should be default). 
4. Click through until project is imported. 
5. Open project settings and make sure that:
6. "Text file encoding" is "UTF-8".
7. "New text file line delimiter" is "Unix".
8. Under `Java Code Style > Clean Up" check `Enable project specific settings` and then `Import...` the `eclipse/cleanup.xml` file.
9. Under `Java Code Style > Code Templates" check `Enable project specific settings` and then `Import...` the `eclipse/templates.xml` file.
10. Under `Java Code Style > Formatter" check `Enable project specific settings` and then `Import...` the `eclipse/templates.xml` file.
11. Under `Java Compiler > Annotation Processing" check `Enable project specific settings` and make sure `Enable annotation processin` is checked and that `Generated source directory` is set to `.apt_generated`.


 set the project dictionary to `eclipse/dictionary`. Please note that LSML uses British English!
6. 
