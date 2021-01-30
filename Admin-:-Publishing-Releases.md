## How to Publish Releases

### Preparation

_** !!!!!     Never publish from the direct branch of the MAJOR version     !!!!! **_

This project uses Lerna, which has automated publishing.

1. Create a 'pre-release' branch for the version.
1. Clone a new copy of the repository.
1. Checkout the new 'pre-release' branch.
1. Change 'lerna.json' to allow publishing from this branch; allowBranch
1. Commit the changes

### Publishing

tbw