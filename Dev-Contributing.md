This section intends to help you get up to speed on contributing to LSML.

# Philosophy
In LSML all work is done towards specific issues in the [LSML issue tracker](https://github.com/EmilyBjoerk/lsml/issues). If there is something you want to fix or improve you need to first create an issue on the issue tracker. It may already be worked on by some one else. This is so that work can be tracked and that I can make patch notes that include all changes easily. 

In general I'm happy to accept patches that are well written, have accompanying unit tests and solve some issue on the issue tracker. Patches must be provided under GPLv3 and come with class level and public method JavaDocs.

# Required software
Follow the steps in [setting up the development environment](Dev-Env-Setup).

## Other useful software
* [Scenebuilder](http://gluonhq.com/labs/scene-builder/) WYSIWYG editor for FXML UI files. I really recommend this if you're going to fidget with the UI.
* [ScenicView](http://fxexperience.com/scenic-view/) Inspect the node structure and CSS classes of any running JavaFX application.
* [WixToolset](http://wixtoolset.org/) Needed only if you plan on building installers. 

# Work flow
LSML uses a pull-request based work flow. The general work flow is something like this:

1. Fork and do your changes in your fork.
1. Pick an issue to work on in the [LSML issue tracker](https://github.com/EmilyBjoerk/lsml/issues). If there doesn't exist a suitable issue create a new one and wait for it to be approved. Commits without an issue referenced will be rejected. 
1. Make sure new files have the GPLv3 preamble. (copy paste from existing files)
1. Make sure that everything uses UTF-8 encoding or the request is rejected!
1. Make sure that `gradle check` passes.
1. Create a [pull request](https://help.github.com/categories/collaborating-with-issues-and-pull-requests/).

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
