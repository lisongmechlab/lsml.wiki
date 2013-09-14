This project uses [Semantic Versioning](http://semver.org/) for versioning. We use the postfix 'rc' to denote release candidates. For example "1.0.0-rc.1" 

New Major or minor pre-release
---
When a new major or minor release (x.y.0) is feature complete in the `develop` branch, a new branch is created from `develop` and named `release-x.y`. Fixes for the `release-x.y` branch are done as branches of `release-x.y` and merged back into the release branch and back ported into `develop`. When the release is ready for testing as a new release candidate, the branch is prepared for release as per the [Release checklist](Dev-Release-Checklist) and built using the [Building instructions](Dev-Building). Then the last commit is tagged as "x.y.0-rc.z". 

New Major or minor release
---
When a pre-release has been deemed stable enough, the `release-x.y` follow the usual steps for preparing a release: [Release checklist](Dev-Release-Checklist) and build using the [Building instructions](Dev-Building). The `release-x.y` branch is merged into `master` and tagged `x.y.0` and the `release-x.y` branch is closed.

New patch release
---
When a patch or hotfix needs to be released the patch is implemented as a branch of `master`, follow the usual steps for preparing a release: [Release checklist](Dev-Release-Checklist) and build using the [Building instructions](Dev-Building). Then merge back into `master` and `develop`. The `master` branch commit is tagged as `x.y.z`.