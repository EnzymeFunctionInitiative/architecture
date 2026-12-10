# GitHub Workflow

Written by Hunter DeMeyer  
Last updated 

This page describes how IGB-RSE uses GitHub to collaborate on software projects.

## Basic Process

On an established project, all changes to the codebase must occur via GitHub issues. New features and bug fixes should be thoroughly described in an issue, and most discussion about the implementation of the code should take place on the GitHub page for that issue. This is so that it is findable and accessible in the future. The full process is as follows.

1. **Create the issue on the GitHub repository. **Use a short but descriptive title (this will become the name of the branch later). In the body of the issue, provide the context for the issue or feature, and any relevant logs or example inputs/outputs. It may be helpful to list the specific files (by path) in the repository that will need to be changed. If the issue has multiple parts or you have a strong opinion on how to break down the issue, consider listing each item with a checkbox. This will outside observers watch the progress of the issue as it is addressed.
2. **Fill out issue metadata. **This includes things such as labels and milestones. Milestones may or may not be in use in the repo but at a minimum each issue should be labeled with its type (bug, feature, etc). Additional labels can be added better describe the changes taking place.
3. **Assign the issue. **Designate someone to work on the issue. This could be yourself or someone else. If it is not the same person as the one who reported/created the issue, be sure that the issue is well-described.
4. **Create a branch. **This step is reserved for the person who is working on the issue. They should create a draft pull request and branch for the issue, then checkout their branch on their local version of the codebase and begin working on it there.
5. **Update the issue as it is addressed. **If there are tasks/checkboxes in the body of the issue, update them as each item is completed. Be sure to commit atomically as changes are made. Tasks in the issue body and commits to the branch should be about 1:1.
6. **Mark the pull request as ready. **Once the desired changes have been made and tested, mark the pull request as ready and request a review from someone else. Accepting a PR you wrote is not allowed; it must be reviewed by someone else (unless there are no other developers on the project).
7. **Merge the pull request. **Once the changes have been reviewed, tested, and approved, they may be merged in to the parent branch. Depending on the size of the project, this might be the main branch, might be a development branch, or might be a milestone-specific branch. Merging the request will close the issue.

## Committing

### Required Reading

- [How to Write a Git Commit Message](https://cbea.ms/git-commit/)

### Takeaways

Git commits should be *atomic. *This means that undoing a particular commit should largely not break anything. It is okay to work on multiple things at once, but when staging commit, make liberal use of `git add -p` (and on that note, use git on the commandline, not in an IDE or graphical application) to surgically select only the relevant parts of each file. 

Commit messages should be in present tense and should sound like a command. It should completed the sentence “This commit will…”. Messages explain the *why *of the *what* visible in the diffs. The subject should be sufficient to describe the change in most cases, because changes are relatively small; if the body is needed, consider including that discussion on the issue or breaking down into multiple commits.

New files should just contain “Initial commit” as their message.


## Branching

### Required Reading

- [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)

Branching strategy will vary significantly between repositories based on project size and maturity, development activity, and number of contributors. git-flow would be for a larger, more active project.

### Minimal Branching Strategy

Version Control Systems are not designed for people to *share *code, they are used so that people can *collaborate* on code. Even with a single developer, branching should eventually be implemented to group commits together and track how issues are resolved; outside stakeholders may care.

At a minimum, every new issue will get a branch. This will stem from the main branch, and will be merged directly back into main when completed.

### Standard Branch Names

Not every repository will use all of these branches; this is meant to be a glossary.

| **Name** | **When to use** | **Qualities** |
| --- | --- | --- |
| `main` | the primary branch, previously called `master` in some repositories but this term is no longer used | Code in this branch should always be production ready and effortlessly buildable |
| `devel` | branch which collects all new features and bugfixes for next large release | code is “nightly” quality. Should mostly work, some new additions might be unstable |
| `<name-derived-from-issue>` | the feature branch should branch from `develop` and merge back into develop | relatively small, isolated, focused changes. Only merged back once thoroughly tested |
| `<release-*>` | when preparing for a new release | allows small last minute mostly cosmetic changes. Not necessary in cases where old releases are not supported, `develop` can be used instead |

## Tagging

Every release should be tagged. Versioning info and what files to supply in a release are to be determined.
