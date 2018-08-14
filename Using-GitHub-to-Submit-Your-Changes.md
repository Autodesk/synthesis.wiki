## Using GitHub to Submit Your Changes

As you can likely tell, Synthesis uses GitHub as its version control software. This section will describe the workflow and conventions used on the Synthesis GitHub repository. An introduction to using GitHub can be found [here](https://guides.github.com/activities/hello-world/).

### General Workflow
In the Synthesis repository, it is very rare that anyone commits directly to the master branch. Instead, each contributor works on a branch, which can then later be merged back into the master branch via pull request. This workflow helps to prevent nasty merge conflicts, makes code reviews more efficient, and creates a streamlined way for QA (quality assurance) to verify that the proposed changes are functional.

Before making a pull request with your changes, make sure that the code you’re submitting is complete; the master branch should ideally be always completely functional. If needed, however, quick fixes can be made before the pull request is approved.

After submitting a pull request, you should request a review from a QA intern and one of the simulator lead developers. When QA and at least one lead developer have approved the changes, one of the repository administrators will merge the pull request.

### Conventions
When it comes to branch naming conventions, there isn’t a lot to keep track of. Here is a list of things to keep in mind when creating a new branch:
* Don’t include names of people in the branch (e.g. `joes-branch`, `Susan`)
* Branch names are typically all lowercased
* Words are separated by hyphens (`-`)
* The name should concisely describe what is being worked on (e.g. `feature-multiplayer`, `hotfix-field-reset`, etc.)

Commit messages should be clear enough to make it easy to look through the commit history and identify the general changes in any given commit. Sometimes a commit description is not necessary if the changes are minimal, but it is usually good practice to write a description if the summary can’t convey everything that was done in the commit. It’s a good idea to avoid commit messages that look like this:
* `Moved some files`
* `It should work now lol`
* `Did a thing`
* `Yeet`
* `Just spilled coffee on my lap and noticed my pet hamster is missing. Let’s call it a night`

Let's continue to the next section: [Writing Conventional Simulator Code](https://github.com/Autodesk/synthesis/wiki/Writing-Conventional-Simulator-Code).