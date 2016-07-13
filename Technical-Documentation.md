Git Workflow
---
The intended workflow for this repository is...
##### Development
- Add new features and enhance current ones in separate branches (feature branches)
- Minor bug fixes should occur directly on the main development branch (master)
- Bug fixes requiring multiple commits, or restructuring of existing code should occur on a separate branch
- Any commit that resolves an issue should [close the issue](https://help.github.com/articles/closing-issues-via-commit-messages) from the commit.
- The main development branch should _always_ build and _always_ at least succeed in the basic process.  It is the responsibility of the maintainer to make this so.

##### Tracking
- Pull requests should be submitted between a feature branch and the main development branch by the main developer on the feature branch once the feature has been tested as working.  From here the changes should be reviewed, then MERGED (not REBASED) into the main development branch.
- Issues should be submitted for any bugs that are not fixed immediately after finding them.  Make sure to include the branch the error occurred on and any other relevant information.