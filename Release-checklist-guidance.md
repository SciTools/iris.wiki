## Release checklist/guidance

Cutting a release of Iris can an involved process that requires a number of steps.
This wiki is an attempt to document those steps so that it becomes quicker and easier to do a release, and so that we can start to see which parts of our release process are ripe for improvement.

Cutting a patch version is much less involved than a major / minor release, but some of the notes here should help to get a sense of some of the things that will need to happen.

**Note:** It is entirely natural to want to squeeze everything that is ongoing into the next release. _Please, please, please_ try to avoid this, as it poses a very real risk of introducing features that aren't quite ready, and of seriously de-railing a release schedule/timeline. Instead, try to treat a release as a continuation of normal development.


### Announcing the intention to cut a (major / minor) release

The first step of cutting a release is to ensure that all Iris developers are aware of the intention. 
The easiest and most consistent way to do that is to open an issue on the issue tracker entitled ``Release v{major}.{minor}.{patch}``.
It is entirely reasonable to ping all Iris developers (e.g. ``cc: @iris-devs``) in the issue description/comments.

Typically, cutting a release takes a number of days, and requires more than one person to ensure that PRs are reviewed and merged in a timely manner.

The assignee of the issue will be the release manager for this release.

It is highly recommended to include a checklist of the tasks that need to be done for the release.

An example of an issue created for this purpose can be seen in https://github.com/SciTools/iris/issues/3038 (note: the issue was created before this guidance was created, so may not follow exactly what is documented here).


### Update the milestone

During a release we should strive for _at most_ four open milestones. These milestones should represent the next major, minor and patch releases, as well as the release that is proposed. For example, if the proposed release is ``8.5.2``: the milestones should be ``9.0.0``, ``8.6.0``, ``8.5.3`` and ``8.5.2``.

### Bring together the "what's new"

The "What's New" document is a place for users to be able to quickly get a summary of what changed. It is constructed before a release from the "contributions" folder in ``docs/iris/src/whats_new``, with a manual editorial process to ensure the document "flows". Details should be documented at [docs/iris/src/whatsnew](https://github.com/SciTools/iris/tree/master/docs/iris/src/whatsnew).

The latest docs builds from all branches on the main Github repo are published under "https://scitools-docs.github.io/iris/<branchname>", e.g. https://scitools-docs.github.io/iris/master/

### Update the standard names table

Iris has a list of standard names that track those of the cf conventions. We need to update our definitions periodically. Download the XML from http://cfconventions.org/documents.html and put it as an update to the "/etc/cf-standard-name-table.xml" file :  Make a PR + get it merged.

### Merge (and close) existing release branches

We need to ensure that old release branches have all of their commits on master. First identify branches that can just be closed by going to the `Branches` tab on GitHub and closing any unused branches with no commits after merge into master (the little vertical line in the graphic).

Any branches still in use (including patch releases ending with an x, which can be reused) must be merged into master.  Do this by clicking 'New Pull Request' next to the branch that needs merging, then get it merged into master. Once the release branch has served its purpose, we should close/delete the branch. Document the commit at which the branch was removed in the release issue.

### Cut the release branch

We have a release branch for major and minor release streams. For example ``2.x`` and ``2.1.x``.

### Update the version string

There is one place where we need to modify the version string in the Iris repository; in [`lib/iris/__init__.py`](lib/iris/__init__.py).
For a release the string should be ``{major}.{minor}.{patch}``.
For development the string should be ``{major}.{minor}.{patch}dev0`` (where the ``{major}.{minor}.{patch}`` is the version of the _next_ release).

### Tag using github

The GitHub releases interface is as good as any to actually tag the release (now that the version string is correct). See other tags for how the message should look. The target for the release can be `master`, or you can point it to the merge commit of the version string update PR. If this PR was the most recently merged, the two are the same!

Once the tag is made, update the version string back to an appropriate development version.

### Push docs

Build the docs against the new tag. Copy the contents of the resultant build/html folder into a new version folder of https://github.com/scitools/scitools.org.uk.
As a separate PR on the scitools.org.uk repo, update the version switcher and the "latest" symlink (e.g. https://github.com/SciTools/scitools.org.uk/pull/204) 

### Push to dissemination channels (pypi & conda-forge)

* ``python setup.py sdist`` then ``twine upload dist/<the_dist_just_built>`` will build and push to pypi.
* Modify the recipe in https://github.com/conda-forge/iris-feedstock. Sometimes this is automatic (e.g. https://github.com/conda-forge/iris-feedstock/pull/35)

### Announce on mailinglist

Announce it to the scitools-iris & scitools-iris-dev mailing list! e.g. https://groups.google.com/forum/#!topic/scitools-iris-dev/E-EpnBdHq9k

### Close the release milestone

Once all is done, make sure the appropriate milestone is closed after release.

### Create the maintenance branch

Make sure there's a branch for maintenance of the release, and so that bugfixes can be made and released. This should be called `v<major>.<minor>.x`. So, for example, if you had just released Iris v2.1.0, there should be a maintenance branch for that release called `v2.1.x`, from which bugfix releases could be cut as required. The first one of these would be v2.1.1, and so on.

To make the maintenance branch:

* Once the release has been made, create a new Iris branch based on `master`. This can be done on GitHub using the "Branch" button: ensure the master branch is selected, then type in the new branch name (such as `v2.1.x`) and hit Enter.
* Create a new branch against the new maintenance branch and update the version string again. For example, for the v2.1.x branch, the version string should be first updated to `v2.1.1dev0`. Submit this as a PR against the new maintenance branch. 
