## How to Publish Releases

### Preparation

_** !!!!!     Never publish from the direct branch of the MAJOR version     !!!!! **_

This project uses Lerna, which has automated revisioning and publishing.

1. Create a 'pre-release' branch from the major release branch. This is used for publishing only.
1. Clone a new copy of the repository.
1. Checkout the new 'pre-release' branch.
1. Change 'lerna.json' to allow publishing from this branch; allowBranch
1. Commit the changes

### Publishing

If necessary, clone the repository and checkout the 'pre-release' branch.

Test the release:
* git pull
* git pull origin V2 (major release branch with changes from merged pull requests)
* npm run bootstrap
* npm test

If there are any issues then stop and fix those now.

