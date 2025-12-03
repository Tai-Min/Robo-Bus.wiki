# GitHub Actions 
There are several actions running on this repo to provide a consistent development pipeline:
* pr_rule_enforcer.yml - Check branch name and commit signoff ([Workflows](https://github.com/Tai-Min/Robo-Bus/wiki/Workflow#general-rules)). This check is required.
* pr_labeler.yml - Label PRs and issues automatically.
* pr_alerts.yml - Look for suspicious stuff, like changes to actions.
* pr_commenter.yml - Post PR comments for outside PRs that don't have write access to the repo.
* test_runner.yml - Performs any necessary testing. Fires after run_tests label was added. Requires manual approval for outside PRs.
* label_remover.yml - Removes run_tests label after it was added.
* create_hw_release.yml - Create zip file containing design / production / docs for a given hw/ project at given commit ID, when finished, an issue is created with the result. This shall be run manually. See [Creating release files](https://github.com/Tai-Min/Robo-Bus/wiki/Workflow#creating-release-files)
* release_publisher.yml - Create pre release draft from an issue comment. This shall be run by commenting /release under an issue created by create_hw_release.yml. See [Publishing pre release](https://github.com/Tai-Min/Robo-Bus/wiki/Workflow#publishing-pre-release)

There are also some supplementary actions:
* hardware_checks.yml - Part of test_runner.yml, runs KiCad specific tests.
* hil_tests.yml - WIP, after hardware is manufactured, create hardware in the loop tests for it.
* stale_branch_watcher.yml - Removes branches created by bots.
* handle_skipped.yml - If specific test is skipped, this is used to set the correct state of this test for test_runner.yml.
* committer_check/action.yml - Check whether PR creator has write access or not.
* comment_remover/action.yml - Remove old comments on a PR posted after rest_runner.yml