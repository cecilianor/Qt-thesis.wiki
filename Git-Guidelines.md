# Introduction

The following document describes how Git will be used during the QT bachelor thesis project. The goals of this document are to:

* Streamline how the Git workspace is used and developed by all team members.
* Improve the overall quality of the project by making commits as consistent as possible between team members.
* Use Git in a professional way by following good practises for Git commits and Markdown text.
* Make it easier to understand developed code at a glance, without having to read the source code itself (at least initially). If something is unclear or wrong with the code, good commits can help locate errors, and roll back to the correct previous version if necessary.
* Document commits in a semantic way. This means using tags like `feature` or `fix`, and providing a commit description.
* Make it easier for QT to take over development after the thesis is done, since they can go back in the logs and see how the system was developed.

# Git Guidelines
## Git Issues
Git issues must be linked to the project's Scrum board. Give the issue a descriptive title, and add additional information in the comment section. An issue called 'Complete Project Plan' without any further description is incomplete and must be updated. Some textual description or (check)list of tasks specifies what needs to be done to complete the issue. Issues can contain a larger set of tasks that are then assigned to smaller 'sub' or 'child' issues. The 'children' must refer back to the original 'parent' issue. This is done to ensure that once the child issues are complete, the parent issue is updated accordingly. It's also good practise to refer to related issues.

### Example from Issue [#5](https://github.com/cecilianor/QT-thesis/issues/5)

The following issue has a title and a description of the work, and it is acceptable during the project. Note how it refers back to a parent issue at the bottom:

```
The Gantt chart must be created to hand in as a part of the 
project plan deliverable. It must contain project specific
activities with milestones and deadlines for when project 
decisions must be made.

Updates #3 once completed.
```

## Git Commit Message Structure
A Git commit message should be structured as follows ([Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/), [Angular Commits Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)):

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

The type is the keyword describing the commit in a semantic way. The two most important `type` keywords are `fix` and `feat`, but others also exist ([Angular Commits Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)). The type and subject must be provided on the first line. For the sake of consistency in the team, leave the subject line non-capitalized. There is no period (.) at the end of the subject line or footer lines, but the body line has that. The subject line must not have more than 50-70 characters, and it's written in the imperative tense (fix), not the present (fix/fixes/fixing) or past tense (fixed). 

The `(<scope>)` is optional and can provide additional contextual information about the item that's being updated, like an element, language, parser, and so on. The `scope` always refers to a noun.

The `<body>` describes the commit content in further detail and is optional to use. Note that further paragraphs in the body start after a blank line.

Finally, you can add a `<footer>` that starts on a new line. The footer refers to issues if the commit updates or is related on an issue. Footers have their own keywords, and the issues are referred to with \# followed by the issue number (like \#2).

### Commit Examples
**Example of a non-semantic commit**:

```
updated bug...
```

This kind of commit should not be written and pushed to Git. It's lacking a keyword and doesn't describe clearly communicate what the commit actually updates or fixes, or if it's related to an issue.

**Example of a semantic commit** (retrieved from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/)):

```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. 
Dismiss incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing 
issue but are obsolete now.

Reviewed-by: Z
Refs: #123   
```

This commit uses semantic keywords and descriptions. It's clear what the commit changes, and the commit refers to an issue. Note that the 'Reviewed-by' section in the footer is optional for us. Only use it if someone else reviews your commit before it's committed.

## Subject Line Keywords Descriptions
The following descriptions are based on convetions by [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/) and [Angular Commits Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines). The `type` keywords to use in the subject line are:

* `fix`: The commit fixes a bug in the code.
* `feat`: The commit adds a new feature to the code.
* `docs`: Updates to written documentation, including fixing typos in text or code.
* `style`: Changes to the \textit{styling of code}, like adding or removing white-spaces, adding semicolons or colons, or reformatting the code.
* `build`: Changes to the build system or external dependencies, like if you change or add dependencies to a project.
* `ci`: Used if the commit changes CI configuration files and scripts.
* `refactor`: Changes to code that don't add features or fix bugs.
* `perf`: Code edits that increase performance.
* `test`: Adding or updating tests.
* `chore`: Used for changes where other keywords don't apply.


## Footer Keywords Descriptions
In the footer, one refers to issue numbers. Git accepts the following keywords in the footer (see [Medium Conventional Commits](https://medium.com/neudesic-innovation/conventional-commits-a-better-way-78d6785c2e08)):

* Close, Closes, Closed: Closes an issue.
* Fix, Fixes, Fixed: Fixes an issue.
* Resolve, Resolves, Resolved: Resolves an issue, so that the issue can now be reviewed before closing it.

Git will update issues in the Git system when these keywords are used, meaning that commits can update, resolve or close issues directly. Prefer using the imperative tense here.

## Markdown Guidelines for GitHub and GitLab Wiki
When writing documents on Git, headers should be used. Headers start with \#, \#\#, ..., \#\#\#\#\#\# followed by a space and mark headers from level \<h1\> to \<h6\>. Emphasis is marked with _italics_, strong emphasis should be marked with **bold**. Refer to the following [Markdown guidelines document](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) or talk to Cecilia if something is unclear.
