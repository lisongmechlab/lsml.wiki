## Setting up the environment
1. Make sure you have gradle installed and on your path.
2. Clone from the git repository.
3. Run `gradle eclipse` (this creates a new eclipse project).
4. Import the project into eclipse.
5. If you're going to be building releases, install the WixToolkit to make installers.

## Release checklist:

1. The code for the release is either in a `hotfix/x.y.z` or `release/x.y.z` branch. 
2. All unit tests succeed.
3. Copy the latest `lsml_datacache.xml` from `%appdata%` to the resources folder as `bundledDataCache.xml` and edit the version number to be the number of the version to be created.
4. Update .ico/splash if needed.
5. Update README.txt if needed.
6. Build with: `gradle -Pversion=x.y.z release`.
7. Install with the newly built installer.
8. Test that the bundled data cache works by renaming your mwo install.
9. Merge the branch containing the code to `master`.
10. Push all relevant branches.
11. Compose release notes from issues.
12. Upload to github and post to mwomercs, ngng, google+ and facebook.