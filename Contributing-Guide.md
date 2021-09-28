# Contributing Guide

## Git

### Branches

* __develop__ - main branch, into which all _feature_ branches have to be merged via pull requests during the sprint
*__pre-release__ - branch for QA checks before release
* __master__ - release branch. At the end of each sprint _develop_ is merged into _main_ and then _main_ could be deployed
* __feature/__ - feature branches that contain only changes associated with a linked issue
* __dev/__ - branches for development

    Naming:

    `<dev/feature>/<nickname>/#N-feature-name`, where N - an issue number

### Pull requests

Direct commits to __develop__ and __master__ branches are restricted, so all changes __MUST__ be done using Pull requests (PR).

* Each PR __MUST__ be reviewed by at least 1 other developer
* Each PR __MUST__ be approved by a reviewer for the merging 
* All status checks (CI tests, analyzers ...) __MUST__ be passed
* Merge __MUST__ be done using a _Squash and merge_ option and resulting commit message should contain a link to issue (#N)

### Commits

#### Squashed Commit Message

`[#N] <type>: <short summary> (#M)`, where N - an issue number, M - an PR number

##### Type

Must be one of the following:

* **build**: Changes that affect the build system or external dependencies
* **ci**: Changes to our CI configuration files and scripts
* **docs**: Documentation only changes
* **feat**: A new feature
* **fix**: A bug fix
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **test**: Adding missing tests or correcting existing tests

##### Summary

Use the summary field to provide a succinct description of the change:

* use the imperative, present tense: "change" not "changed" nor "changes"
* don't capitalize the first letter
* no dot (.) at the end