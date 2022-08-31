# Philosophy
In LSML all work is done towards specific issues in the [LSML issue tracker](https://github.com/EmilyBjoerk/lsml/issues). If there is something you want to fix or improve you need to first create an issue on the issue tracker. It may already be worked on by some one else. This is so that work can be tracked and that I can make patch notes that include all changes easily. 

In general I'm happy to accept patches that are well written, have accompanying unit tests and solve some issue on the issue tracker. Patches must be provided under GPLv3 and come with class level and public method JavaDocs. Each PR must affirmatively state that you hand over copyright over the changes made in the PR to LSML so that the license of LSML remains intact.

# Before you start
If you haven't already done so, please follow the steps in [Getting Started](Getting-Started-Developing).

## Other useful software
* [Scenebuilder](http://gluonhq.com/labs/scene-builder/) WYSIWYG editor for FXML UI files. I really recommend this if you're going to fidget with the UI.
* [ScenicView](http://fxexperience.com/scenic-view/) Inspect the node structure and CSS classes of any running JavaFX application.
* [WixToolset](http://wixtoolset.org/) Needed only if you plan on building installers. 

# Work flow
LSML uses a pull-request based work flow. The general work flow is something like this:

1. Pick an issue to work on in the [LSML issue tracker](https://github.com/lisongmechlab/lsml/issues). If there doesn't exist a suitable issue create a new one and wait for it to be approved. Commits without an issue referenced will be rejected.
1. Create or [sync your fork's `develop` branch to upstream](https://docs.github.com/en/get-started/quickstart/fork-a-repo#configuring-git-to-sync-your-fork-with-the-original-repository).
1. Assign the issue to yourself or let a contributor know that you'd like to work on it. Ask a contributor for input on the problem, they may be able to provide useful insights.
1. Make your changes.
1. Make sure that everything uses UTF-8 encoding.
1. Check for spelling and proper grammar in comments etc.
1. Make sure that `gradle check` passes. You can use `./gradlew spotlessJavaApply` to fix any formatting errors.
1. Create a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/) and mention the issue that the PR is fixing and other necessary info in the PR comment.
1. In the event that the `develop` branch changed in a way to create a collision with your PR you may need to resolve those. Please prefer to [rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase) upon `develop` in that case.

# Pre-Pull-Request-Checklist
* Do all new files include the GPLv3 preamble? (copy paste from existing files)
* Do all new classes have a class level JavaDoc annotated with author and purpose of the class?
* Do all new non-trivial methods have a JavaDoc describing their arguments and method behaviour?
* Do all classes and methods which have had changes in their behaviour had their JavaDoc updated?
* Are there unit tests that cover all new or changed behaviours (except UI)?
* Are all files encoded using UTF-8? 
* Does `gradle check` complete without errors?
* Does the code compile cleanly without warnings (except `@Deprecated`)?
* Does the code adhere to the [SOLID principles](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)).
* Does the code actually fix the issue?
* Does the patch apply cleanly to the `HEAD` of `develop` on the main repository?
* Does all commit messages reference an issue on the issue tracker?
