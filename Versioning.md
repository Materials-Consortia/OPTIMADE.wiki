The procedure for releasing a new version is as follows:

 * Remove the `-develop` suffix from the version number in the `optimade.md` specification
 * Check that the current version is internally consistent
 * Merge the `develop` branch into the `master` branch
 * tag the master branch with the new version number, e.g. `v0.9.8`


Note: For historical reasons, versions `v0.9.6` and `v0.9.7` were never tagged.
By default, however, it is understood that the version number should only be increased *after* a new release has been made.