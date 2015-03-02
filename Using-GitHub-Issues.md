# Issue Tracking

We're using the GitHub issue tracker for this repository both to manage bugs, feature requests etc. and to help us keep some kind of handle on how we're progressing.

We have a set of milestones defined as two week time boxes, and an initial distribution of high level issues corresponding to work packages in the basic minimal project plan. In addition, we have labels which allow us to mark an issue by domain (i.e. which part of the project it concerns), by type (bug, new feature, enhancement etc), by validity (in particular the 'wontfix' and 'invalid' labels) and an additional pair relating to scheduling. If an issue has been pulled forward and is being dealt with earlier than expected I will tag it with the 'timeline:Brought Forward' label, and conversely if it's slipped out of its expected time-box it'll be tagged with 'timeline:Slipped'. A quick search for these labels will hopefully provide a reasonable overview of any unexpected timings.

Multiple labels can, and will, be assigned to any issue.

At the end of each milestone time-box, I'll remove the milestone association for any uncompleted issues, tag with the 'Slipped' label and work out where best to schedule them in the oncoming time-boxes. Hopefully this won't happen too much.

For each milestone I've added my availability within that time-box, if you're involved it'd be handy for you to do the same.

Some helpful links:

* [All open issues](https://github.com/camsci/meteor-pi/issues)
* [All issues tagged with 'timeline:Slipped'](https://github.com/camsci/meteor-pi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Top+Level+Functionality%22+label%3Atimeline%3ASlipped)
* [All milestones](https://github.com/camsci/meteor-pi/milestones)

When committing code, documents and any other resources into the repository you should tag the issue to which they pertain in the commit message. This can be done by simply including the string '#[ISSUE_NUMBER]' within the commit message - note that there are certain special messages which will automatically close issues, for example including 'closes #456' in a commit message would automatically mark issue number 456 as closed. Anywhere you write markdown within github can reference an issue by number, simply type the '#' followed by the issue number. Commits, milestones, tags and branches can be references similarly - if we use this mechanism appropriately it will be possible to navigate between changes in the repository and the issues that motivate those changes.

More links:

* [Closing issues from commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/)
* [General help about issues on GitHub](https://help.github.com/articles/about-issues/)
* [Markdown syntax - refer to this when editing issues, comments, commit messages etc.](https://guides.github.com/features/mastering-markdown/)