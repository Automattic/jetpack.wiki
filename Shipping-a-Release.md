#### After the string freeze, generate strings to be translated

* `grunt addtextdomain` and commit -- This will add the text domain to any new translatable strings that are missing it.
* `grunt makepot` and commit -- This will make a new POT file containing the translations to upload to GlotPress.
* [In GlotPress](https://translate.wordpress.com/projects/jetpack/), make sure there is no existing `dev` project. If there is one, see the 2 last steps at the bottom of this page. Then create a new empty `dev` project.
* Validate any good to go pending (waiting for approval) strings on the current Jetpack subproject.
* In GlotPress, branch the latest release into the `dev` project, using the follow CLI script in your wpcom sandbox:
`$ php ~/public_html/glotpress.dir/gp/scripts/branch-project.php -s jetpack/3.X -d jetpack/dev`
Ping @yoav if you run into any issues there.
* Still in GlotPress, make sure only 2 versions are marked active: current, and `dev`.
* Upload the `.pot` file you generated above to `dev`.
* Post on +i18n to let the Global team know that there are new strings pending translation.
* Once all the strings are translated, export translations from GlotPress to GitHub: in your local copy of Jetpack, run:
`php tools/export-translations.php DIRECTORY SOURCE_URL`
e.g. `php tools/export-translations.php https://translate.wordpress.com/projects/jetpack/3.6`
* Commit the generated .po and .mo files.

#### Prepare the update for release in GitHub

* Update version numbers, in `jetpack.php` plugin headers, `package.json`, and the `JETPACK__VERSION` constant.
* Add a changelog to `readme.txt`, but do _not_ update `Stable Version` until after it's deployed on WordPress.org. Update the WordPress Core version requirements and supported versions.
* If you want to ship everything in master, if you can, rebase the current release branch (which should be entitled `branch-#.#`).  If this is a point release or there are things in master that we don't want to ship yet, just cherry-pick the changesets that you want out.
* [Draft a new release](https://github.com/Automattic/jetpack/releases/new) off of the current release branch on GitHub.  Make sure to specify whether it's a public or pre-release version.  This will create a tag in GitHub.

#### Deploy the release from GitHub to WordPress.org's SVN and ship. 

* First, make sure you've got the release you'd like to push to SVN tagged as a release.
* From the project root, run `./tools/deploy-to-svn.sh <tag>`
* This will have checked out a clean version of the svn repo and copied the git version over.
* `cd /tmp/jetpack/trunk/`
* `svn status` -- then `svn add` anything that needs adding, or `svn rm` anything that needs removing.
* Review the commit.  Make sure you're not changing the `Stable Tag:` if this is just a beta release!
* `svn ci` -- write up a good commit message and link to GitHub for the full changelog.  This commit may take a few minutes!
* `svn cp ^/jetpack/trunk ^/jetpack/tags/<tag>` -- and provide a commit message.  This will run quickly as it's operating wholly on the remote svn server and not moving anything about between remote and local.
* `cd /tmp/jetpack/tags/` and `svn up <tag>` -- will pull the newly formed tag back down for modifying stable tags or anything else you may need to do.

If the directions above are vague or unclear, ping @georgestephanis for help.

#### Cleanup

* On GitHub, update the `master` branch version number to -dev for the subsequent major release number.
* In GlotPress, rename the `jetpack/dev` project into `jetpack/X.X` (don’t forget to change the slug name).
* In GlotPress, delete the oldest Jetpack version using `bin/i18n/delete-gp-project-and-content.php` in your wpcom sandbox.