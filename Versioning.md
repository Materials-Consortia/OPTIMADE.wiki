The procedure for releasing a new version is as follows:

 1. Check that the specification is internally consistent and "ready for release"
 1. `develop`: Remove the `-develop` suffix from the version number in the `optimade.md` specification
 1. `master`: Merge the `develop` branch into the `master` branch
 1. `master`: tag the `master` branch with the new version number, e.g. `v0.9.8`
 1. `develop`: increase the patch version number to reflect the next release target (e.g. `v0.9.8` => `v0.9.9`) and append the `-develop` suffix


Note: For historical reasons, versions `v0.9.6` and `v0.9.7` were never released/tagged.
By default, however, it is understood that the version number should only be increased *after* a new release has been made.