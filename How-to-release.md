The steps for preparing for a new release are the following:

1. Create a release branch (e.g. `release/v0.1.1`) and switch to that branch.
2. Replace the version number in the `VERSION` file to the appropriate value (e.g. `0.1.1`)
3. Submit a Pull Request. You'll need the approval of at least one reviewer.
4. Once merged, create a [GitHub Release](https://github.com/pravega/pravega-operator/releases/new) based on `master` and using the appropriate tag version (e.g. `v0.1.1`). In the description, enumerate the changes of the release, i.e., bug fixes, new features, changes, etc.
5. Once the release is created, a new git tag will be automatically created. Make sure that [Travis CI](https://travis-ci.org/pravega/pravega-operator) correctly identifies the tag (i.e. the job header should explicitly show "Tag v0.1.1") and triggers deploy stage to push the Docker image to Docker Hub (i.e. at the end of the Travis log, you should spot a "Deploying application" message. Expand it to see the full log). 
6. After the release, update your `master` branch (`git pull`), switch to a new branch (e.g. `git checkout -b issue-XXX-update-0.1.1`), edit the `VERSION` number to include a `+git` suffix (e.g. `0.1.1+git`), and submit a new PR to update the version. 