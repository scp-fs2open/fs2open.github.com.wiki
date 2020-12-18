# Overview
To ensure a proper code review, every change to the code base (master branch) must go through a GitHub pull request. This rule applies to all members, including those who have push access to the repo.

The exceptions to this rule are exclusive to member made branches that were made during the SVN days of the repository (such as the zookeeper branch), and the wxfred2 branch which is still in its infancy. These branches may Eventually (TM) be phased out.

Contributions include new features, bug fixes, enhancements to existing features, and refactors. When making a new Pull Request, please use the tags we have provided to help reviewers quickly identify what your pull request is about.

# Branching Strategy
* The `master` branch is not worked on directly, instead all contributions are done via Pull Requests (PR).
* Releases are tags on `master`, they do not get their own branch.
* Contributions get their own branch and this branch gets a PR.  Once the PR is complete and the branch is merged, that branch may not reused.

## If Contributions depend on another branch that's still in the PR review stage:
* If the contribution is logically similar to the dependent branch:
   1. The contribution gets merged into that branch while its in the PR review stage
* If the contribution is not logically similar to the dependent branch:
   1. The contribution is a turned into PR draft until the dependent is merged into master.
   2. Once the dependent is merged, `master` is then merged into the contribution's branch and the PR draft is then turned into a PR review.

# Recommended Practices
* Don't rebase a branch that's in PR review, unless the new root commit is the current head of `master`
    * If you want to tidy up your branch with rebase, do it before sending it into the PR review.
* Don't force-push your local branch to the remote branch while it is in PR review, unless necessary.
    * Example: An old PR passed the CI tests, but was not reviewed or merged in before another PR which may conflict with it.  A rebase on master plus a force-push is allowed here in order to check for conflicts and restart the CI tests.
* Every commit must be buildable and retail runnable.

# Acknowledgements and Special Thanks
[SelfGamer](https://github.com/SelfGamer) for branching strategy tips.

