First of all, thank you for considering contributing to LSML!

# Installing the correct JDK
Please install the JDK of current minimum Java version required for LSML which is Oracle JDK 8u301. It has to be Oracle JDK [^1]. This is so that as developers we can make sure that the applicationi runs on the minimum version.

Due to compatibility issues, upgrading to Java 9+ has [proven hard](https://github.com/EmilyBjoerk/lsml/issues/714).

# Getting the Source
It's your choice to use the GitHub application to manage your source code or use git directly from the command line.

Since you're contributing you will need to fork the main repo, do your work in the fork and create a pull-request. See [GitHub: Contributing to Projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects).

Always remember that you need to pull from upstream to your fork, and then pull from your fork to get upstream changes before starting to work on a new issue.

# Make sure you can run from source
LSML uses [Gradle](https://gradle.org/) and contains a hermetic wrapper for it. All that is needed to compile and run LSML from source is a correctly configured JDK and a terminal (Windows CMD will do, but Powershell is recommended, or any Linux/Mac shell).

* Under Powershell/CMD: `.\gradlew.bat run`
* Under Linux/Mac: `./gradlew run`

Below I will use `./gradlew`, please replace with `.\gradlew.bat` if running under Powershell/CMD.

If this doesn't work there are usually two possible causes:

1) Your Java environment isn't set up properly. Make sure that `java` is on your `PATH` and make sure that `JAVA_HOME` is set.
2) You're not using Orcale JDK 8. You'll see this by having lots of errors about package/symbol not found.

# Installing the IDE
It's highly recommended that you use [IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=windows) as your IDE. Although you can use any IDE you like, the intgrations of gradle plugins etc are only tested on IntelliJ IDEA which is considered the "blessed" editor. The rest of this document assumes you're using IntelliJ IDEA, if not it's up to you to adapt the instructions :)

# Setting up the IDE
Import the LSML source code as a Gradle project into IntelliJ IDEA and then [install and enable the `google-java-format` plugin for the LSML project](https://github.com/google/google-java-format#intellij-android-studio-and-other-jetbrains-ides).

Make sure that encoding is set to UTF-8 for all files and set the spellchecker to British English.

Make sure that you can build and run LSML from the IDE. The class to launch is: `org.lisoft.lsml.view_fx.LiSongMechLab`

Congratulations! You're all done to start developing.

# Fixing as Issue

1. Find an issue to work on, all pull requests must be addressing an existing issue. Feel free to create one if needed. 
1. Check in with other contributors, they might have some valuable insight before you get started.
1. Assign the issue to yourself.
1. [Update your fork to be up-to-date with upstream](https://docs.github.com/en/get-started/quickstart/fork-a-repo#configuring-git-to-sync-your-fork-with-the-original-repository).
1. Make your code changes.
1. Make sure that `./gradlew check` passes. You can use `./gradlew spotlessJavaApply` to fix any formatting errors. Pull requests that do not pass `./gradle check` as tested by the automated CI system will not be merged until the checks pass.
1. Create a commit and [pull request](https://docs.github.com/en/get-started/quickstart/contributing-to-projects).
1. In the event that the `develop` branch changed in a way to create a collision with your PR you may need to resolve those. Please prefer to [rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase) upon `develop` in that case.

[^1]: LSML uses JavaFX which is not bundled with other JDKs than oracle. There's a free standing JavaFX dependency, but that requires Java 11+, and LSML is prevented from upgrading by dependencies that don't play nice with Java 9+.