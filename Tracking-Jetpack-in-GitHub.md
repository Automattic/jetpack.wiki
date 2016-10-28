For every release, we will have a milestone that contains everything that is slated for that release.  <strong>Issues/PRs should not be mass-punted from one release to the next.</strong>  When getting punted from a release, issues/PRs should either have their milestone removed completely (from which they will need to be triaged), or they should be put into the "Not Currently Planned" milestone, which is any issue/PR that is valid, but not currently scheduled for inclusion in the point release or the next two major releases.

Any new feature/major bug fix going in gets tagged with "Master Issue" and either "[Type] Bug Fix", "[Type] Enhancement", "[Type] Janitorial" or "[Type] Feature".  Initially, it should be tagged as "[Status] Proposal". If it's something that's absolutely required for this release, it gets tagged "[Priority] Blocker" so we know at a glance that it can't be moved to a future release.  It's also tagged with its' area of the plugin as usual.  The text of the master issue should be the proposed implementation, and that text should ALSO be posted as the first comment (more on this in a second)

If an issue is fairly involved, it may also make sense to create a GitHub project for it, and that project should be linked to from the “Master Issue”.  Any sub-issues created to track portions of a master issue should be tagged “Subissue” and refer back to the master issue # as the first line in the issue body so that they can easily be filtered.  Sub-issues should start at "[Status] In Progress".

Any PRs would then get connected to that master issue, and conversation should take place within the master issue, with the <em>original post being regularly updated with the current state of things</em>, so that anyone can see, at a glance, where the issue stands, but they can read through the comments for more context.  The Jetpack Lead and Release Lead should review any master issues for the upcoming release weekly (as part of their call) to make sure that the main post body is up to date.  The last line of the main post body should always be “Last Updated: DATE"

The issue then gets updated as it moves through the process, from proposal to in progress to review needed to review complete to merged.

<h2>Tag Details</h2>

<h3>Tags: Type</h3>

<ul>
<li><em>Bug</em>: Something that is broken in the current public version of Jetpack</li>
<li><em>Feature</em>: An all-new feature</li>
<li><em>Enhancement</em>: An update to an existing feature</li>
<li><em>Janitorial</em>: Under-the-hood cleanups/improvements</li>
</ul>

<h3>Tags: Status</h3>

<ul>
<li><em>Proposal</em> (Issues): For a master issue, at this point it is being considered. Before leaving this status, there should be a clear plan for execution, designs should be completed (if needed), and there should be developers responsible for implementation. <strong>Only the Jetpack Lead should move a master issue out of the Proposal stage</strong>.</li>
<li><em>In Progress</em> (Issues/PRs): At this point, an issue has finalized designs and developers working on it.  When development is complete, it should be moved to "Needs Review".  <strong>Master issues should stay "In Progress" until all of their PRs are merged, at which point they should transition to "Needs Testing"</strong>.</li>
<li><em>Needs Review</em> (PRs): This status indicates that a PR is in need of code review. Once that code review is complete, it should be moved to the "Needs Testing" status, unless the code reviewer also tested it, in which case it can move straight to "Ready to Merge"</li>
<li><em>Needs Design Review</em> (Issues/PRs): This status indicates than input from Jetpack Design is needed.  It's unique in that it can coexist with other statuses.</li>
<li><em>Needs Testing</em> (PRs): At this point, a PR is complete and has been code reviewed, it just needs to be tested. Upon successful testing, it should move to "Ready to Merge".</li>
<li><em>Ready to Merge</em> (PRs): From here, PRs have been completed, reviewed and tested.  From here, the Release Lead (or the Jetpack Lead, if needed) should do a final code review/test run and merge the PR.</li>
</ul>

<h3>Tags: Priority</h3>

<ul>
<li><em>Blocker</em>: This is an issue that we can't ship without.  If it's not ready, the release needs to be delayed, the issue cannot be punted to a future release.</li>
<li><em>High</em></li>
<li><em>Medium</em></li>
<li><em>Low</em></li>
</ul>

<h2>Example Master Issue and Subissue formatting</h2>

<h3>Master Issue</h3>

```
Synopsis: One or two sentences about what this Master Issue is aiming to achieve.

Project: (Optional, if you are using a GitHub project to track the components of this MI, link to it here)

Responsible: The GitHub username(s) of the parties responsible for handling this issue. (these users should also be set as responsible through GitHub)

User experience: This should go into detail on what the user should experience using this feature/enhancement/fix

Technical approach: Any notes on how we'll attack things from a technical standpoint

Designs: This should be screenshots of the design

Complete: A number from 0-100 representing (approximately) how far along this is

Difficulty:  A number from 0-5 representing (approximately) how difficult this is

Last Updated: Date (by @username)
```

<h3>Subissue</h3>

<strong>Note that subissues may be issues or PRs</strong>

```
Master issue: #1234

Synopsis: One or two sentences about what this subissue is aiming to acheive.

Responsible: The GitHub username(s) of the parties responsible for handling this subissue.

Details: further information/details as appropriate.
```