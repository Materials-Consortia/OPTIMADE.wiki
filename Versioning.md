The procedure for releasing a new version is as follows:

 1. Check that the specification is internally consistent and "ready for release"
 1. `master`: Merge the `develop` branch into the `master` branch (use the GitHub interface: "New pull request", and make sure to select to merge `develop` into `master`)
 1. `master`: Remove the `-develop` suffix from the version number in the title of the `optimade.md` specification. (Create separate PR merging into `master`.)
 1. `master`: Use the GitHub interface to create a release in `master` with the new version number, e.g. `v0.9.8`. (Make sure to select to tag `master` as the UI will default to `develop`.) This will create a tag in the git repository.
 1. `develop`: Merge `master` back into `develop` to keep develop consistent with the commits in `master`.
 1. `develop`: Increase the patch version number to reflect the next release target and add `-develop` suffix to the version number in the title of `optimade.md` specification (e.g., `v0.9.8` => `v0.9.9-develop`).

Note: For historical reasons, versions `v0.9.6` and `v0.9.7` were never released/tagged.
By default, however, it is understood that the version number should only be increased *after* a new release has been made.

**Note**: Upon the next release (v0.10.1, change [this page on the OPTiMaDe website](http://www.optimade.org/optimade) so that it links to the master and develop branches of GitHub, rather than copy-paste it. Maybe reuse the text from the README.md explaining the meaning and suggested use of the two branches. Then, remove this note.