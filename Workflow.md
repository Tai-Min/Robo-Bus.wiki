
This repo is for collaborators only for now. Outside PRs won't be accepted at this moment.
# General rules
* A branch name shall start with either prefix: <br/>
    * repo/ - Main change is repo's workflow related (actions, etc.)
    * docs/ - Main change is related to the documentation (i.e markdown or media files)
    * bug/ - Main change is related to a bug in either hw/fw/sw
    * devel/ - Main change is related to general development of the project
    * feature/ - New feature proposal
    * private/ - For private usage, but can't be merged to master branch.
* Linear history is required within the repo
* Commits to master branch require signoff

# Electronics workflow
## Creating a PR
* If there are any changed KiCad files, assign run_tests label for ERC, DRC and graphical output.

## Creating a release candidate
* WIP, add action to prepare release files such as gerber files

## Testing release candidate
* WIP, add manual scripts for testing electronics 