* `grunt addtextdomain` and commit -- This will add the text domain to any new translateable strings that are missing it.
* `grunt makepot` and commit -- This will make a new POT file containing the translations to upload to glotpress.
  * Upload the generated pot file to [WordPress.com's GlotPress instance](https://translate.wordpress.com/projects/jetpack/) and let someone on the i18n team know (likely Jenia).  Directions on how to do this are here: http://wp.me/p1HpG7-2rA
* Update version numbers, in `jetpack.php` plugin headers, `package.json`, and the `JETPACK__VERSION` constant.
* Add a changelog to readme.txt, but do _not_ update `Stable Version` until after it's deployed on WordPress.org. Update the WordPress Core version requirements and supported versions.
* If you want to ship everything in master, if you can, rebase the current release branch (which should be entitled `branch-#.#`).  If this is a point release or there are things in master that we don't want to ship yet, just cherry-pick the changesets that you want out.
* [Draft a new release](https://github.com/Automattic/jetpack/releases/new) off of the current release branch on GitHub.  Make sure to specify whether it's a public or pre-release version.  This will create a tag in GitHub.
* Deploy to WordPress.org and ship.  There are some tricks to this, if the following directions are vague or unclear, ping @georgestephanis for help.
* Update the `master` branch version number to -dev for the subsequent major release number.

== How to deploy a tag from GitHub to SVN ==

* First, make sure you've got the release you'd like to push to SVN tagged as a release.
* From the project root, run `./tools/deploy-to-svn.sh <tag>`
* This will have checked out a clean version of the svn repo and copied the git version over.
* `cd /tmp/jetpack/trunk/`
* `svn status` -- then `svn add` anything that needs adding, or `svn rm` anything that needs removing.
* Review the commit.  Make sure you're not changing the `Stable Tag:` if this is just a beta release!
* `svn ci` -- write up a good commit message and link to GitHub for the full changelog.  This commit may take a few minutes!
* `svn cp ^/jetpack/trunk ^/jetpack/tags/<tag>` -- and provide a commit message.  This will run quickly as it's operating wholly on the remote svn server and not moving anything about between remote and local.
* `cd /tmp/jetpack/tags/` and `svn up <tag>` -- will pull the newly formed tag back down for modifying stable tags or anything else you may need to do.