1. Click "Draft a new release" [here](https://github.com/WPIRoboticsProjects/GRIP/releases) and set the version to `v[release number]` (eg. `v1.5.1-RC2` or `v1.6.0`). You can save a draft of the release without publishing it.
2. Checkout whatever commit you want to publish as a release.
3. Run `git tag v[release number]`
4. Run `git push upstream --tags` (assuming that you have this repository (ie. not your fork) set as 'upstream').
5. [Travis CI](https://travis-ci.org/WPIRoboticsProjects/GRIP) and [AppVeyor](https://ci.appveyor.com/project/JLLeitschuh/grip) will automatically build OS specific installers and upload them into the release.
6. Publish the release.
7. Highly recommended that a release is assembled for windows x86, as this has not been automated, and uploaded by hand.
