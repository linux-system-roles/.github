## Updating the vendored ansible-pcp code

The role vendors
[ansible-pcp](https://github.com/performancecopilot/ansible-pcp) in
`vendor/github.com/performancecopilot/ansible-pcp` as a git subtree, and uses
the vendored roles as sub-roles. The
[`update_vendored_pcp.sh`](update_vendored_pcp.sh) script updates the vendored
code with the latest ansible-pcp code, so that the role can be developed and
tested against it, including with an ansible-pcp pull request which has not
been merged upstream yet:

```bash
./update_vendored_pcp.sh                          # ansible-pcp main
./update_vendored_pcp.sh --pr 106                 # ansible-pcp pull request 106
./update_vendored_pcp.sh --source ~/ansible-pcp   # a local ansible-pcp checkout
```

The script only updates the working tree - it does not create any git
commits. Review the changes with `git diff`, test the role, and revert the
changes with plain git commands when done - the script prints the exact
commands to use. It strips the `performancecopilot.metrics.` collection
namespace from the synced tasks, and merges the vendored ansible-test sanity
ignores into the `.sanity-ansible-ignore-*.txt` files in the repository root,
so that `tox -e collection` ships them with the local collection.

The [subtree sync workflow](.github/workflows/subtree.yml) runs the script
with `--create-pr` to create the ansible-pcp sync pull request - you can use
the same command yourself, from a clean checkout of the main branch:

```bash
./update_vendored_pcp.sh --create-pr
```
