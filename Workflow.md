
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

# Hardware workflow
## Creating a PR
* If there are any changed KiCad files, assign run_tests label for ERC, DRC and graphical output.

## Creating a release candidate
TODO: rewrite this
1. Create schematics + PCB with test points / test jumpers, marked as revision n.0 (i.e 0.0) where n is an increment of 1 of a previous release
2. Create a pre release with production files and docs (schematics, pcb) in pdf format
3. Assembly
4. Create or run existing associated tests
5. If not passed go back to start and increase revision's suffix by 1
6. Remove test points / test jumpers
7. Create a pre release candidate with production files and docs marked as revision (n+1).0
8. Rerun tests if possible
9. If not passed (somehow) go back to start and increase revision's suffix by 1

## Testing release candidate
* WIP, add manual scripts for testing electronics 