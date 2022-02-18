# Overview
To help streamline how a new release would be handled here is a small list with the necessary steps:

1. Create a forum post saying that we plan on a new release soon which contains a call for modders and users to bring breaking bugs or critical missing features to our attention so those can be fixed or added before the release. Features would only be added for mods that are close to completion.
2. Once those issues have been resolved (or none have been reported) we add a **RC-1** tag for the latest commit on the master branch. Based on that commit the first release candidate build is compiled.
3. If bugs are found those are fixed and a new RC tag is created and new builds are posted. GOTO 3.
4. If no bugs are reported the current release candidate will be relabeled as the final release and that commit is tagged as the release version.

# Details
Since this an involved procedure require collaboration between play testers and developers to resolve bugs, it would be beneficial to set some sort of dates and scheduling so that folks can prepare their daily work lives should they need or want to.  With that in mind, here are some "firm" policies regarding the New Release Procedure:
* The Release Cycle begins on the last Friday of a business quarter, with the next month dedicated to bug hunting.
  * Should there be any features that are not ready for merging, they are turned into a PR draft and labeled with "Waiting for Stable"
  * There is a hard time limit of 1 week to decide if a feature should be merged or not after the start of the cycle. After this time limit, it is pushed back after the release
* Each week has one Release Candidate, published every Friday.  This is so that, in theory, folks can use their weekends to help playtest and look for bugs.
  * There shall not be more than one RC per week unless special circumstances require it. The reasoning here is that, since this is a volunteer group, there is no guarantee that testers and developers will be able to test the changes on such short notice.  The one-per-week limit also allows for contributors that don't have the typical weekend days off to participate without feeling left out or pressured.
* The target date set on the Github milestone is when the cycle *begins*.  Due dates don't work well with our volunteer organization because we can't guarantee qualified people will be available to go through with the RC.
* The target date is set as the second to last Friday of the month.
* All during the Release Cycle, new features will not be merged (unless they are critical to a mod's development) and instead only **High Priority** bugs, as determined by the [Bug Triage Project](https://github.com/scp-fs2open/fs2open.github.com/wiki/Code-Contributions), shall be considered.
  * Only **High Priority** bugs and their fixes determine if another Release Candidate is required.  If there are no **High Priority** items that pop up (and subsequently resolved) after a Release Candidate becomes available, and at least one week but at most two weeks have passed, then that Candidate becomes Final.
* Should a new bug occur at any point during the Release Cycle, it must be thoroughly diagnosed and prioritized accordingly before a new Release may be published.  Crashes, Freezes, and Regressions due to changes between RC's will always be a High Priority item.
* **_!!All bugfix PR's during a release cycle must have an attached issue!!_**  This is so that potentially high-priority items don't slip through the Bug Triage project, since it is the primary means of determining if a Release Candidate is eligible for publishing as Final.

# How to trigger a release cycle

Make sure `cmake/version.cmake` contains the right version number. Edit `ci/post/release.mako`, remove the past changelog if there is any, add the changelog for the new release and commit your changes.

Once you're done, tag the last commit as `release_<major>_<minor>_<build>`, push that commit, and then push the tag.  Release candidates have the same process except the tags are of the form `release_<major>_<minor>_<build>_RC<iteration>`.

Once the tag is pushed will trigger the release action.  To watch the progress, open [the Actions tab on GitHub](https://github.com/scp-fs2open/fs2open.github.com/actions) and look for a new entry labelled `Build Release package`. That run will list all of the individual jobs that are part of the release process and will allow you to re-run failed job in case of some intermittent failure (i.e. during the Qt5 installation). Once everything is done, the build should show up on the GitHub Releases tab, a forum post should be on HLP and the build show up on Nebula.


# Point Release Cycles
Starting in October 2021, we're trying out release cycles for so-called "point releases."  These are releases that are done between the normal scheduled releases and include only bugfixes and a few QoL adjustments.  There are two styles of point release cycles, first of which is called "hotfix style" and the second of which is called "half cycle style."

The hotfix style is triggered whenever a high-priority bug is found after publishing a standard release, and is one that can not wait to be addressed by the next standard release.  The selection of said bugs is at the discretion of the SCP.  These bugs are marked as high priority, milestoned to a point release version (such as 21.4.1), and the point release cycle has a motus operende similar to standard cycles (release candidate on the weekend, up to two weeks of testing).

The half cycle style is triggered half-way between standard release cycles (2 months), and has a motus operende similar to standard cycles (release candidate on the weekend, up to two weeks of testing).

Both point release cycle styles will include only bug fixes, cleanups, refactors, and qualifying QoL features (as determined by the SCP).  During the point release cycle, all qualifying changes may be included in the release, even ones that only address low-priority issues.