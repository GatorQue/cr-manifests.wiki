# Coding Guidelines

## Formatting
* Indentation uses 2 spaces instead of tabs
* Continuing previous line indentation uses 4 spaces

## Naming conventions
* Upper camel case for class names (e.g. MyClass)
* Lower camel case for method names (e.g. myMethod)
* Lower camel case for parameter and member variables (e.g. myParameterVariable)
* Issue number will be used for the Git flow feature branch name and code changes to document issue resolution.

# Version Control
Git will be used for all version control (except perhaps binary asset management). Google Repo tool will be used to pull multiple Git repositories together. Git Flow branching technique will be used for feature development and for production releases.

## Initial setup of development environment
See the Development Environment Wiki page to setup the tools used for development and then follow the following steps.
1. Create project directory
   1. `mkdir cosmicrover`
   2. `cd cosmicrover`
2. Use Google Repo tool to download cr-manifests git repository
   1. `repo init -u https://github.com/GatorQue/cr-manifests.git`
   2. `repo sync -j 16`
      1. NOTE: The -j 16 allows for downloading 16 Git repositories in parallel

### Add new CosmicRover project

### Setup Git flow for a Git repository
Git flow must be initialized first before using the git-flow Git module scripts. This is typically done at the setup of a new CosmicRover project as described below:

1. Perform the Add new CosmicRover project steps (if not done yet)
2. Change directories to the new project repository folder
   1. `cd cosmicrover\project folder`
   2. `git config --add gitflow.origin` \`git remote\`
   3. `git flow init`
      1. Accept all default values

### Create a Git flow feature branch

### Deliver a Git flow feature branch
