## Release checklist/guidance

Cutting a release of Iris can an involved process that requires a number of steps.
This wiki is an attempt to document those steps so that it becomes quicker and easier to do a release, and so that we can start to see which parts of our release process are ripe for improvement.

Cutting a patch version is much less involved than a major / minor release, but some of the notes here should help to get a sense of some of the things that will need to happen.


### Announcing the intention to cut a (major / minor) release

The first step of cutting a release is to ensure that all Iris developers are aware of the intention. 
The easiest and most consistent way to do that is to open an issue on the issue tracker entitled ``Release v{major}.{minor}.{patch}``.
It is entirely reasonable to ping all Iris developers (e.g. ``cc: @iris-devs``) in the issue description/comments.

Typically, cutting a release takes a number of days, and requires more than one person to ensure that PRs are reviewed and merged in a timely manner.

The assignee of the issue will be the release manager for this release.

It is highly recommended to put a checklist of the items that the release will definitely need.

An example of an issue created for this purpose can be seen in https://github.com/SciTools/iris/issues/3038 (note: the issue was created before this guidance was created, so may not follow exactly what is documented here).






Update the milestone

Previous release tickets that document the checklist for specific releases can be found at  and https://github.com/SciTools/iris/issues/3038.
