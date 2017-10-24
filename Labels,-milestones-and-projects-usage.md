> This page is in draft form. The iris-dev mailinglist will eventually be used to ratify it.

# Projects

GitHub's projects feature will be used to manage iterations/sprints carried out by groups of Iris developers.
Projects are for short-lived iterations (up to a maximum of around 4 weeks), not for ongoing feature classifications (instead, labels should be used classifying features).

Issues should not be created for project board *tasks*. Issues are primarily for bug reports and feature requests. 


# Milestones

It is only possible to assign one milestone to a GitHub issue/PR. We aim to classify _every_ issue/PR with a realistic milestone. In order to avoid a never ending stream of work targeting the next release (and we therefore can never reach the next release), we default to targeting the release _after_ the next. To make this concrete (and avoid the "perpetually tomorrow" issue) we will use the actual version numbers, rather than "next release" and "next next release".

Once a release has been made the associated milestone will be closed down, and any remaining issues/PRs moved into the next release.

Milestones will not be used for features themselves - that is the role of projects and labels.


# Labels

Taking inspiration from https://robinpowered.com/blog/best-practice-system-for-organizing-and-tagging-github-issues/ we will strive for consistent labelling of issues/PRs

### Generic labels

A set of managed "generic" labels will be used to describe common types of issues/PRs:

* ``Experience-needed: low`` | ``Experience-needed: high`` - likely level of **Iris** experience needed to complete
* ``SemVer: major`` | ``SemVer: minor`` | ``SemVer: patch`` - the kind of release that would be needed
* ``Status: Needs review`` | ``Status: Blocked`` | ``Status: Decision needed`` | ``Status: Stalled`` | ``Status: Needs info`` | ``Status: Needs labelling`` |  ``Status: Out of scope`` | ``Status: Known issue``
* ``Type: bug`` | ``Type: feature`` | ``Type: question`` | ``Type: documentation``

### Ephemeral labels

Ephemeral labels are useful to group issues/PRs. In addition, they may be used for classifying from which project an issue/PRs emanates.

All ephemeral labels will be prefixed with ``Feature: <name of feature>`` and MUST be closed when the feature is complete. Feature labels may be long-lived (though not indefinite programmes of work) and span multiple projects.
