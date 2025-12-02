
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
Versioning uses major.minor.patch(d/rc) format, where:
* major - Major changes within schematics, like new MCU, new functionality, modified functionality that breaks compatibility with previous releases
* minor - Minor changes that do not break compatibility with previous releases, such as different USB Hub IC, added some status LEDs, etc.
* patch - Bug fixes within the circuit, trace rerouting, test points / jumpers removal
* d - Development board with test points / jumpers
* rc - Release candidate, successor of the "d" board with testing stuff removed

### Development workflow:
0. New board starts with version 1.0.0d
1. Create / edit schematics + PCB with test points / test jumpers
2. Create a pre release with production files and docs (schematics, pcb) in pdf format
3. Assembly
4. Create or run existing associated tests
5. If not passed go back to start and edit versioning accordingly to new edits
6. If passed then switch to release candidate workflow
### Release candidate workflow
1. Remove test points / test jumpers and edit versioning from <CURRENT_VERSION>d to <CURRENT_VERSION>rc
7. Create a pre release candidate with production files and docs
8. Rerun tests if possible
9. If not passed, depending the severity of problems, switch back to development workflow or keep the release candidate workflow for minor fixes
10. If passed, create release candidate with the same commit id as the working pre release board

## Testing release candidate
* WIP, add manual scripts for testing electronics 