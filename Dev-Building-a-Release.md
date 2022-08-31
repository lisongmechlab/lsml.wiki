Make sure you have [WixToolset](http://wixtoolset.org/) installed and on your path!

This project uses [Semantic Versioning](http://semver.org/) for versioning. Pre releases for major versions use the previous version with three nines and pre-release version. For example pre-release for `3.3.0` would be `3.2.9993` for pre-release 3. And pre-release 5 for `4.0.0` would be `3.4.9995` if the last stable version is `3.4.x`.

1. Make sure `gradle check` succeeds.
1. Update .ico/splash if needed.
1. Update README.txt if needed.
1. Build with: `gradle -Pversion=x.y.z release`.
1. Install with the newly built installer.
1. Test that the bundled data cache works by renaming your MWO install temporarily.
1. Push relevant branches and tags.
1. Compose release notes from issues.
1. Upload to github and post to mwomercs forums and facebook.

## Do not commit a `data_cache.xml` with a version number other than `(develop)` to the repository!
The automated CI servers doen't have an MWO install (obviously...) and thus are reliant on the data cache being present. And to run from the data cache the version number must match what the CI server is running and this will always be `(develop)`. 