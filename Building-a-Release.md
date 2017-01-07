Make sure you have [WixToolset](http://wixtoolset.org/) installed and on your path!

1. Make sure `gradle check` succeeds.
2. Copy `data_cache.xml` from `%appdata%\LiSoft\LSML` to `src\main\resources` and edit the version number at the top of the file to match the version you are building.
4. Update .ico/splash if needed.
5. Update README.txt if needed.
6. Build with: `gradle -Pversion=x.y.z release`.
7. Install with the newly built installer.
8. Test that the bundled data cache works by renaming your MWO install temporarily.
10. Push relevant branches.
11. Compose release notes from issues.
12. Upload to github and post to mwomercs forums and facebook.