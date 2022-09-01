## Table of Contents

1. [Branch Creation Convention](#branch-creation-convention)
2. [Commit Messages](#commit-messages)

# Branch Creation Convention

When creating branches to perform task and complete features, there is a standard on the naming convention of the branches so it is easier to track and keep consistent. This guide will show you on how to create the branches, name them, and keep a consitent log of what is completed.

## Creating a branch

You can create a branch in 1 of 2 ways. There is not one way that is better than the other, they both do the same thing in the end.

### Git Bash Terminal

The first way is to create the branch to git bash using terminal commands.

- The following command will create a branch on your local machine where all your changes will be stored.

  ```sh
  $ git checkout -b [name_of_your_new_branch]
  ```

- Once the branch is created on your local machine, you will then need to push the branch to github so that it can be seen and put up for pull request to be reviewed. This command will push your branch to the github origin.

  ```sh
  $ git push origin [name_of_your_new_branch]
  ```

### Github

The second way that a branch can be created is by going through github.com.

- The first step is to navigate to the repo that you want to create a branch for. Next, you will want to navigate to the `Code` tab of the repo and click on the box that says the current branch (Default it will say `master`).

    <img src="https://user-images.githubusercontent.com/67570772/187789407-e3631b01-3f88-40ce-a067-0e796f2dc85a.png" width="300" height="50">

- Once you have the box open you can click into the input box that says `Find or create a branch...`, type in the branch name and hit create.

    <img src="https://user-images.githubusercontent.com/67570772/187789258-021c5dbb-bf0f-439b-97e0-e9f49365575b.png" width="300" height="220">

- Now that your branch is created you can go into your git bash terminal and run the following commands.

  ```sh
  $ git fetch
  $ git checkout [name_of_your_new_branch]
  ```

## How to name your branch?

Too keep branch naming consistent and understandable we will follow the standards laid out by [Code Insight](https://codingsight.com/git-branching-naming-convention-best-practices/). In our case the main groups that will be a prefix for branch naming are:

1. `bugfix` - A bugfix that is not urgent but needs fixed.
2. `feature` - A new feature being added or imporvement.
3. `test` - Pertains to anything dealing with testing.
4. `documentation` - Ticket dealing with research or documentation.
5. `hotfix` - Meaning a urget fix for a breaking change.

Since this is a project for hydroponics and each branch needs a unique identifier in order to be tracked and attached to the issue. The project prefix on branches will be `HYDRO` along with the ticket number.

- Then after the ticket number you will want a short description of what this branch will be doing.
- Them template to follow is as follows:

  ```
  [bugfix|feature|test|documentation|hotfix]/HYDRO-[ticket-number]-[description]
  ```

### Example

The following branch names are valid and a good example explaining each name.

```
- bugfix/HYDRO-1-fixing-drop-down-issue-in-grid

- feature/HYDRO-2-adding-new-users-grid-layout

- test/HYDRO-3-adding-test-around-apis

- documentation/HYDRO-4-researching-on-how-plants-can-grow-best

- hotfix/HYDRO-5-production-ui-is-not-responding
```

# Commit Messages

We will also have a standard to follow for commit messages which is nicely laid out by [Coventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Having clean and proper commit message will help logging and issue tracking a lot easier in the long run. The commit message format is as follows:

```
HYDRO-[ticket-number]: [description]
```

- So for example if a new feature is being developed to add a notifications page, an acceptable commit message will look like this:

  ```
  HYDRO-1: Adding new notifications page
  ```

  Also having to many commits on a branch can be hard to follow and track an issue. Squashing or reseting your commit messages on your branch before it is put up for Pull request is good practice. The following command shows the format to squash your commits into one:

```sh
$ git reset --soft origin/HEAD
$ git add .
$ git commit -m "<MESSAGE>"
$ git push --force
```

# Release Versions

In order for easy tracking and rebasing, each repo has versioning when a pull request is merged. This mainly applies to the `Hydro API Microservice` and `Hydro UI` repositories. By default when a pull request is merged with no specification of the version type it should bump, it will do a patch bump by default. When an admin or someone with merge powers merges a PR (Pull Request), then can write the commit message to merge it with. The follow options are how to do version management:

```
HYDRO-[ticket-number]<[patch | minor | major]>: [description]
```

- The release format is as follows: `v[Major].[Minor].[Patch]`

A user of the pull request can also control the versioning as well. If their last commit message contains one of the version bump types in the correct format. When it is merged, all commits get merged into the last commit message and will do the expected version bump.

# Pull Request

In each repo the pull request template is set by default. When you create a PR it will add the appropriate code owners and description template to be filled out to explain what the PR is exactly doing. The PR tempalte is as follows:

```
# What Changed
- Explain what the PR is doing and what things will change with these merged changes.

# Testing
- Explain how these changes can be tested and confirm that they are working as expected.

### Screenshots
- If applicable, if the changes can be tested easily. Include screenshots to confirm that it is working correctly

## Linked Issue
- Link the ticket that this PR is addressing. This can be done by using the `#` symbol (eg. `#16`)
```

## Codeowners

Pull request currently require 2 approvals, where at least 1 of the approvals is a codeowner of the project (If it is applicable). These codeowners are set on each repository depending on the requirements and files that have been modified. The pull request can not be merged unless this check passes.

## Build Status

About 90% of the repositories in this organization have unit testing built in. Therefore it has a github workflow to confirm that the project can be built and pass all the test with your changes.

- When you push changes to your branch it will run the github workflow to see if they pass. If they do not pass then it will tell you the reason it did not pass. In this case the PR will not be able to be merged since the `build` of your branch is failing. Once the branch has a successful build it can be merged into the master branch.
- The build status of your branch can be checked and tracked under the `Actions` tab of each repo.
