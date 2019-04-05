[Travis CI](https://travis-ci.com/) is a continuous integration provider for Linux and macOS. We use it for exhaustive testing on Linux and some testing on macOS.

The running tests can be seen at https://travis-ci.com/MDAnalysis/mdanalysis

Travis CI is [installed as a GitHub app](https://github.com/MDAnalysis/mdanalysis/settings/installations) and configured with read access to all repositories in the MDAnalysis org.

On Travis CI (specifically, on travis-ci.com) the settings are
- General
  - ON: [build pushed branches](https://docs.travis-ci.com/user/web-ui/#build-pushed-branches)
  - ON: [Build pushed pull requests](https://docs.travis-ci.com/user/web-ui/#build-pushed-pull-requests)
  - OFF: Limit concurrent jobs 
- Auto Cancellation (_Auto Cancellation allows you to only run builds for the latest commits in the queue. This setting can be applied to builds for Branch builds and Pull Request builds separately. Builds will only be canceled if they are waiting to run, allowing for any running jobs to finish._)
  - ON: [Auto cancel branch builds](https://docs.travis-ci.com/user/web-ui/#auto-cancel-branch-builds)
  - ON: [Auto cancel pull request builds](https://docs.travis-ci.com/user/web-ui/#auto-cancel-pull-request-builds)
- Environment variables
  - none
- Cron Jobs
  - none configured
  - (However, there still seems to be a cron build for master)

Note that sometime in 2018 MDAnalysis was migrated from travis-ci.org to travis-ci.com as part of a reorganization/consolidation of services by Travis CI. There's still old history at https://travis-ci.org/MDAnalysis/mdanalysis/builds