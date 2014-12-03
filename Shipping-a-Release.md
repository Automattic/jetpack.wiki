* `grunt addtextdomain` and commit -- This will add the text domain to any new translateable strings that are missing it.
* `grunt makepot` and commit -- This will make a new POT file containing the translations to upload to glotpress.
* Update version numbers, in `jetpack.php` plugin headers, `package.json`, and the `JETPACK__VERSION` constant.
* Add a changelog to readme.txt, but do _not_ update `Stable Version` until after it's deployed on WordPress.org. Update the WordPress Core version requirements and supported versions.
* If you want to ship everything in master, if you can, rebase the current release branch (which should be entitled `branch-#.#`).  If this is a point release or there are things in master that we don't want to ship yet, just cherry-pick the changesets that you want out.
* [Draft a new release](https://github.com/Automattic/jetpack/releases/new) off of the current release branch on GitHub.  Make sure to specify whether it's a public or pre-release version.  This will create a tag in GitHub.
* Deploy to WordPress.org and ship.  There are some tricks to this, if this still hasn't been fleshed out in this wiki article, ping @georgestephanis for help.
* Update the `master` branch version number to -dev for the subsequent major release number.