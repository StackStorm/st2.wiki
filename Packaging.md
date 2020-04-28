## Repositories ##

We have four different Packagecloud (RPM/Deb) package repositories:

| Environment |                              staging                             |                          production                       |
| ----------- | ---------------------------------------------------------------- | --------------------------------------------------------- |
| unstable    | [`1`](https://packagecloud.io/StackStorm/staging-unstable)       | [`2`](https://packagecloud.io/StackStorm/unstable)        |
| stable      | [`3`](https://packagecloud.io/StackStorm/staging-stable)         | [`4`](https://packagecloud.io/StackStorm/stable)          |

Code gets promoted through the following repositories:

1. [**StackStorm/staging-unstable**](https://packagecloud.io/StackStorm/staging-unstable) - the current state of `master`
2. [**StackStorm/unstable**](https://packagecloud.io/StackStorm/unstable) - latest `master` that passed end-to-end tests and promotion workflows at the scheduled daily time
3. [**StackStorm/staging-stable**](https://packagecloud.io/StackStorm/staging-stable) - current “release candidate”, aka the latest commit on a release branch (should only change while a release is actively taking place)
4. [**StackStorm/stable**](https://packagecloud.io/StackStorm/stable) - tagged releases, i.e. `3.0`, `3.1`, `3.1.1` - should only get updated when there is a release