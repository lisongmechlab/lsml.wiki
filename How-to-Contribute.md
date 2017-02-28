This section intends to help you get up to speed on contributing to LSML.

# Philosophy
In LSML all work is done towards specific issues in the [LSML issue tracker](https://github.com/EmilyBjoerk/lsml/issues). If there is something you want to fix or improve you need to first create an issue on the issue tracker. It may already be worked on by some one else. This is so that work can be tracked and that I can make patch notes that include all changes easily. 

In general I'm happy to accept patches that are well written, have accompanying unit tests and solve some issue on the issue tracker. Patches must be provided under GPLv3 and come with class level and public method JavaDocs.

# Required software
To be able to build and contribute to LSML you will need:

* JDK 8u121 or later
* A Git client of your choice
* [Eclipse](https://eclipse.org/) as it has integrated Gradle support. Get "Eclipse Java" not the "Java EE" (enterprise edition) package.
* The "e(fx)clipse" plugin to Eclipse (install it from the marketplace in Eclipse `Help -> Eclipse Marketplace` and search). Otherwise you will get a bazillion "java problems" when you import the project. It also adds some smart features for working with FXML files.

Technically you can use any IDE and/or stand alone Gradle client as long as the code submitted passes the checklist further down. Note that LSML has compiler settings and formatting rules in the repository for Eclipse which you will have to replicate in whatever IDE you choose to use if you don't use Eclipse.

# Other useful software
* [Scenebuilder](http://gluonhq.com/labs/scene-builder/) WYSIWYG editor for FXML UI files. I really recommend this if you're going to fidget with the UI.
* [ScenicView](http://fxexperience.com/scenic-view/) Inspect the node structure and CSS classes of any running JavaFX application.
* [WixToolset](http://wixtoolset.org/) Needed only if you plan on building installers. 

# Work flow
LSML uses a pull-request based work flow. The general work flow is something like this:

1. Register on GitHub if you haven't already. 
2. Create a fork of LSML on your GitHub account. 
3. Clone the fork to your local computer using any git client of choice. 
4. Import LSML as a gradle project into Eclipse.
5. Make sure Eclipse is setup to use UTF-8 encoding for all files in LSML source repository.
6. Import the LSML formatting standard from `formatter.xml` and apply it to the LSML project in eclipse.
7. Pick an issue to work on in the [LSML issue tracker](https://github.com/EmilyBjoerk/lsml/issues). If there doesn't exist a suitable issue create a new one and wait for it to be approved. Commits without an issue referenced will be rejected. 
8. Create a branch for the issue you want to work on in your fork.
9. Write the code and unit tests for the issue.
10. Make sure `gradle check` passes.
11. Commit your changes and link the issue you're working with by tagging it with hashtag and issue number, like so: `#412` in your commit message.
12. Push the commit to your fork.
13. Create a pull request towards `develop` on https://github.com/EmilyBjoerk/lsml.

Once the pull request is in, I will code review it and if it looks good it will be merged to develop. Otherwise I will give feedback on what needs to be fixed and when we're both happy you can re-submit the pull request. 

You also need to periodically sync your fork to changes that occur in the main repository. 

More information about working with forks on GitHub can be found in the GitHub documentation here:
https://help.github.com/categories/collaborating-with-issues-and-pull-requests/

# Pre-Pull-Request-Checklist
* Do all new files include the GPLv3 preamble? (copy paste from existing files)
* Do all new classes have a class level JavaDoc annotated with author and purpose of the class?
* Do all new non-trivial methods have a JavaDoc describing their arguments and method behaviour?
* Do all classes and methods which have had changes in their behaviour had their JavaDoc updated?
* Are there unit tests that cover all new or changed behaviours (except UI)?
* Are all files encoded using UTF-8? 
* Does `gradle check` complete without errors?
* Does the code compile cleanly without warnings (except `@Deprecated`) using compiler settings in `.settings/org.eclipse.jdt.core.prefs`? If you're using Eclipse it should read them automatically when you import the project, if the file got overwritten during the import, restore it from the repository. If you're using some other IDE you need to open the file in a text editor and figure out the matching settings in your IDE.
* Does the code adhere to the [SOLID principles](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)).
* Does the code actually fix the issue?
* Does the patch apply cleanly to the `HEAD` of `develop` on the main repository?
* Does all commit messages reference an issue on the issue tracker?
