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

**Test the release:**
* git pull
* git pull origin V2 (merge the changes from the major release branch)
* npm run clean
* npm run bootstrap
* npm test

If there are any issues then stop and fix those now.

**Publish the release:** (Automated so be 100% sure!)
* npm login (permission to publish all NPM packages is required)
* npm run publish

If there are any issues then stop and fix those now. And publish again.

**Commit the release:**
* git tag --list (check that the new tags are present)
* git diff origin/V2 (check the changes from the publishing, i.e. version numbers, change logs, etc)
* npm test (check again that all tests pass)
* git push
* git push --tags
* Create a NEW PULL REQUEST from the 'pre-release' branch to the major version branch
* Review the NEW PULL REQUEST and add a comment.

**Push the release to JSCAD Website:**

Create a new set of documentation: (Within the same local repository as above)
* tar -zcvf ./docs.tar.gz ./docs
* scp ./docs.tar.gz jscad@51.254.125.191:jscad-git/docs.tar.gz

Push the release contents:
* log into the production host as 'jscad'
* cd jscad-git
* mv docs docs-yyyy-mon-dd
* tar xvf docs.tar.gz
* become www-data to access the website contents
* cd /var/www/jscad.xyz/release
* ./distribute.sh
* rsync --delete --recursive --times --itemize-changes /home/jscad/jscad-git/docs/ ./docs
* rsync --delete --recursive --times --itemize-changes ./docs/ /var/www/jscad.xyz/public_html/docs

Verify the changes were completed by accessing the website and the documentation.

**Post a notification to the User Group:**
* follow the contents of previous notices