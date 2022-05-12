# Trunk Based Development

The group will adhere to the principles of trunk based development ([https://trunkbaseddevelopment.com/](https://trunkbaseddevelopment.com/)) where all team members collaborate on a single branch called “trunk” or “main”. Other branches should have a short lifespan and flow through a pull-request style code-review and build automation before merging into the “trunk”/main branch, ensuring a healthy “trunk”/main branch and avoiding significant merge conflicts. Team member contribution to the “trunk”/main branch should be frequent as to adhere to the principle of Continuous Integration (CI).

# Branching model

There are four types of branches with their explicit intention:

- `feature/<meaningful-name>-<issue-number>`: A supporting branch that exists to add additional functionality to the application
- `fix/<meaningful-name>-<issue-number>`: A supporting branch that exists to fix a bug that has been found in ‘production-ready’/delivered code
- `refactor/<meaningful-name>-<issue-number>`: A supporting branch where functionality does not change, but the code is transformed often with the intent of improving its quality
- `main`: The HEAD of the main branch is always in a ‘production-ready’ state. It should always compile and should reflect changes that are ready for the next release

Should the team utilize GitHub issues, these can be appended as shown above to the branch names, giving a better overview of the purpose of the branch. 

# GitHub Action

The team utilizes GitHub actions as a tool for Continuous Delivery (CD). The purpose of setting up this GitHub action is QA of code submitted to the “trunk”/main branch, ensuring that the “trunk”/main branch is free of bugs and always compiles. 

```yaml
# This workflow will build a Go project
name: Build

# Controls when the workflow will run
on:
  # Triggers the workflow on pull request events but only for the main branch
  pull_request:
    branches: 
      - main 

jobs:
  # This workflow contains a single job called "build"
  build:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    steps:
      # Checks-out the repository under $GITHUB_WORKSPACE, so the job can access it
      - uses: actions/checkout@v2
      
      - name: Set up Go
        uses: actions/setup-go@v2
        with:
          go-version: 1.18

      - name: Build
        run: go build -v ./...
        working-directory: ./src
```

# Tasks

The team also utilizes a pull request template, which contains 9 different checkboxes that a reviewer must check before accepting the pull request.

This template checks that:

- All acceptance criteria for the specific user story is met
- The code adheres to the clean code principles that the team wants to focus on
- The features added have gone through the process of peer review
- There is no known defects in the code
- All submitted code should include tests and should pass the tests run by the GitHub actions
- All submitted code must be thoroughly documented, which includes in-code documentation as well as adding the relevant documents to the GitHub Wiki or ReadMe if necessary.