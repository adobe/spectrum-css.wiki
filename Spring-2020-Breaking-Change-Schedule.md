# What is coming?

There have been a lot of breaking design and API changes (eg. renaming) in the last few months.  We're making a push this spring to catch CSS up with where the design side is.  This document aims to provide an initial view of the priority order for when these changes will drop.

# Risk to consumers
Because of the new individual versioning capabilities, breaking changes will be opt-in via beta releases for a while.  The current 2.0 css code will be in bugfix mode in the meanwhile.  When a critical mass of beta updates are available, a CSS 3.0 bundle will be created, but the ability to mix and match 2.0 and 3.0 components will still be possible.  This should buffer consumers from having to pick up a large batch of breaking changes at once.

# Schedule
The schedule for these issues is determined by placing them projected sprints.  Each sprint is it's own issue milestone.  There is also a collective [milestone for V3/Breaking work](https://github.com/adobe/spectrum-css/projects/11).  A project for each sprint will be used to provide backlog and progress view for the milestones.



# Engineering process
1. create a Spectrum CSS branch off of `rtl`, copy in Dialog from RSP V3
2. commit the changes
3. change the author of the commit to @rsnow (`git commit --amend --author="Rob Snow <``rsnow@adobe.com``>"`), or whoever authored the component changes
4. update all examples in `.yml` files to use the new markup 

    (the RSP V3 fork does not have `.yml` files with updated examples)

5. add a migration guide for the breaking changes 

    (similar table as we did for Typography)

6. send a PR against the `rtl` branch
7. start review 