PRs from forks will not be able to run danger check given token security issues (see [issue 948](https://github.com/SwiftGen/SwiftGen/issues/948)). Here's the process on how to deal with them:

1. Create a new branch in this repo, cutting it from the PR that branch is targeting (usually `develop`). Some typical names I often use for those are e.g. `<fork name>/<fork branch name>`, `<fork/author name>/<pr number>`, or `run-ci-for/<pr number>`
2. Pull the change from that fork into that new branch
3. Open a draft PR whose only aim will be to have GitHub trigger the CI checks on that branch. Because the status of CI checks is linked to the commit SHA1 the checks ran on, and both the original PR from the fork and your new draft PR from the local branch will contain the same commits, that will allow the checks on the original PR to be updated as well.
4. Continue pulling new commits from the original PR from the fork into the draft PR as they come, to trigger CI on new commits as necessary
5. Once the original PR gets approved then merged, your draft PR should get auto closed by GitHub, as they both made the same commits land in the same target branch. If not (eg the original PR got new commits that you didn't pull in the draft "sync" PR before the original PR got merged, so they were not equivalent at time of merging), you can close the draft PR manually once the original has landed.
6. Then, following our [Community Continuity Guidelines](https://github.com/SwiftGen/SwiftGen/blob/stable/COMMUNITY.md), you might want to give push access to the contributor who opened that PR from their fork in the first place (by adding them to [the CoreContributor team on our org](https://github.com/orgs/SwiftGen/teams/corecontributors/members)), so that next time they might want to contribute they can do so directly from the repo instead of their fork, avoiding us to have to do that dance again.

---

So for a PR number 1234 from a contributor who forked the repo under the username/org `Alice/SwiftGen`, trying to merge their branch `featureXYZ` from their fork into our `develop` branch, the commands would look like:

```sh
$ git checkout develop && git pull
$ git checkout -b run-ci-for/alice-1234-featureXYZ
$ git pull git@github.com:Alice/SwiftGen.git featureXYZ
```