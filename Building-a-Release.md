Make sure you have [WixToolset](http://wixtoolset.org/) installed and on your path!

This project uses [Semantic Versioning](http://semver.org/) for versioning. Pre releases for major versions use the previous version with three nines and pre-release version. For example pre-release for `3.3.0` would be `3.2.9993` for pre-release 3. And pre-release 5 for `4.0.0` would be `3.4.9995` if the last stable version is `3.4.x`.

1. Make sure `gradle check` succeeds.
2. Copy `data_cache.xml` from `%appdata%\LiSoft\LSML` to `src\main\resources` and edit the version number at the top of the file to match the version you are building. Make sure your MWO install is patched and then run LSML once from your IDE first so that the file is updated!
4. Update .ico/splash if needed.
5. Update README.txt if needed.
6. Build with: `gradle -Pversion=x.y.z release`.
7. Install with the newly built installer.
8. Test that the bundled data cache works by renaming your MWO install temporarily.
10. Push relevant branches.
11. Compose release notes from issues.
12. Upload to github and post to mwomercs forums and facebook.

## Do not commit a `data_cache.xml` with a version number other than `(develop)` to the repository!
The Travis CI server doesn't have a MWO install (obviously...) and thus is reliant on the data cache being present. And to run from the data cache the version number must match what the CI server is running and this will always be `(develop)`. 