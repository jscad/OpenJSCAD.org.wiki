## How to Publish Releases

### Preparation

_** !!!!!     Never publish from the direct branch of the MAJOR version     !!!!! **_

This project uses Lerna, which has automated revisioning and publishing.

1. Create a 'release' branch from the major release branch. This is used for publishing only.
1. Clone a new copy of the repository.
1. Checkout the new 'release' branch.

### Publishing

If necessary, clone the repository and checkout the 'release' branch.

**Test the release:**
* git checkout release
* git pull
* npm install
* npm run bootstrap
* npm test

If there are any issues then stop and fix those now.

**Publish the release:** (Automated so be 100% sure!)
* npm login (permission to publish all NPM packages is required)
* npm run publish

If there are any issues then stop and fix those now. And publish again.

**Commit the release:**
* git diff origin/master (save the changes to CHANGELOG, which will be used for annoucements)
* git push
* git push --tags

**Review and Merge the release:**
* Create a NEW PULL REQUEST from the 'release' branch to the trunk branch
* Review the NEW PULL REQUEST, and approve if all looks fine.
* Merge the NEW PULL REQUEST to the trunk branch _**DO NOT SQUASH MERGE, USE NORMAL MERGE**_

**Publish the release to JSCAD Website:**
* log into the production host as 'jscad'
* sudo -u www-data bash
* cd /var/www/openjscad.xyz/release
* ./distribute.sh
* Verify the changes were completed by accessing the website and the documentation

**Post a notification to the User Group:**
* follow the contents of previous notices