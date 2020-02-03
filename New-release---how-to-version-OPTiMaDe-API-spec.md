The procedure for releasing a new version is as follows:

1. `develop`: Merge PRs that should go into the release.
   Check that the specification is internally consistent and "ready for release".
1. `develop`: Create PR that updates the version in the spec. Merge this PR against `develop` as the last thing before releasing.
1. `master`: Merge the `develop` branch into the `master` branch:
   1. Create PR on GitHub ([Link](https://github.com/Materials-Consortia/OPTiMaDe/compare/master...develop)).
   1. Use `git` on your local machine to merge `develop` into `master` once all CI checks have passed.
      1. Fetch all (`git fetch --all -p`).
      1. Checkout `master` (`git checkout master`, if you have never checked out `master`, first do `git branch master origin/develop`, if `origin` is the remote for `Materials-Consortia/OPTiMaDe`).
      1. Run `git merge --ff-only origin/develop`.
      1. If this was successful, push to `origin`, i.e., `git push`.
         Note: If this was _not_ successful, you should merge a "fixing" PR into `develop` that makes it possible to merge using fast-forwarding (`ff`).
1. `master`: Use the GitHub interface to create a release on the latest commit in `master` with the new version number, e.g. `v1.0.0`. (Make sure to select to tag `master` as the UI will default to `develop`.) This will create a tag in the git repository.
1. `develop`: Increase the patch version number to reflect the next release target in the title of the `optimade.rst` specification (e.g., `v1.0.0-rc1` => `v1.0.0`).
   This should be done with a PR against `develop`.

Note: For historical reasons, versions `v0.9.6` and `v0.9.7` were never released/tagged.
By default, however, it is understood that the version number should only be increased *after* a new release has been made.