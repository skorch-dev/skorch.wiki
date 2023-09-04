# How to create a new release of skorch

1. check project board for new release: everything done?
1. create a new branch (`release-X.Y.Z`)
1. change `VERSION` to new version
1. update `CHANGES.md`
   1. rename `UNRELEASED` section to new version
   1. create new `UNRELEASED` section
   1. update links at the bottom of `CHANGES.md`
1. use git grep `TODO` to find and fix deprecations for the new version
1. commit any changes
1. write a nice summary with the highlights of the current release
1. push changes
1. create PR
1. challenge, then merge PR -- add the summary to the commit message
1. ensure that current state of master is fetched
1. run `PYTORCH_VERSION=1.8.1 ./scripts/deploy.sh stage` (use a recent pytorch version)
1. verify test results and package on [pypi testing](https://test.pypi.org/project/skorch/)
1. run `PYTORCH_VERSION=1.8.1 ./scripts/deploy.sh live` (use a recent pytorch version)
1. verify test results and package on [pypi](https://pypi.org/project/skorch/)
1. create `v<VERSION>` tag using github [release tool](https://github.com/skorch-dev/skorch/releases) and add the summary
1. after the release, update the `VERSION` again, this time to the next higher patch version + `dev` (e.g. `0.9.0` -> `0.9.1dev`)
1. check that a new [stable build](https://readthedocs.org/projects/skorch/builds/) of the docs was triggered on readthedocs
1. release on [conda-forge](https://github.com/conda-forge/skorch-feedstock) by merging automatically created PR (requires access, so ping BenjaminBossan or, if not available, dhirschfeld)