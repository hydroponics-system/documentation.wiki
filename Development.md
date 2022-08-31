## Table of Contents

1. [Branch Creation Convention](#branch-creation-convention)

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

&emsp;&emsp;<img src="https://user-images.githubusercontent.com/67570772/187789407-e3631b01-3f88-40ce-a067-0e796f2dc85a.png" width="300" height="50">

- Once you have the box open you can click into the input box that says `Find or create a branch...`, type in the branch name and hit create.

&emsp;&emsp;<img src="https://user-images.githubusercontent.com/67570772/187789258-021c5dbb-bf0f-439b-97e0-e9f49365575b.png" width="300" height="220">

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

### Example

The following branch names are valid and a good example explaining each name.

```
- bugfix/HYDRO-1-fixing-drop-down-issue-in-grid

- feature/HYDRO-2-adding-new-users-grid-layout

- test/HYDRO-3-adding-test-around-apis

- documentation/HYDRO-4-researching-on-how-plants-can-grow-best

- hotfix/HYDRO-5-production-ui-is-not-responding
```
