# Updating requirements.txt

As a developer you may want to bump a version in `requirements.txt`. This is a bit more involved in StackStorm due to the various modules included in the project. Below are the steps to make this happen in the proper way:

1. Update the version in `fixed-requirements.txt`
2. Run `make requirements`
  a. Every component/sub-package that is already marked as using the package in their `in-requirements.txt` will get updated with the new version.
3. Add and commit all changed files to `git` and create a PR

# requirements.txt pinning tricks

1. https://github.com/StackStorm/st2/pull/4895#issuecomment-604267729