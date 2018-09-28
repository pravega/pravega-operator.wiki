The steps for preparing for a new release are the following:

1. Create a release branch (e.g. `release/v0.1.1`).
2. Replace the version number in the `VERSION` file to the appropriate value (e.g. `0.1.1`)
3. Submit a Pull Request. You'll need the approval of at least one reviewer.
4. Once merged, create a [GitHub Release](https://github.com/pravega/pravega-operator/releases/new) based on `master` and using the appropriate tag version (e.g. `v0.1.1`). In the description, enumerate the changes of the release, i.e., bug fixes, new features, changes, etc.
5. Once the release is created, a new git tag will be automatically created. Make sure that [Travis CI](https://travis-ci.org/pravega/pravega-operator) correctly identifies the tag and triggers deploy stage to push the Docker image to Docker Hub. 