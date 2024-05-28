### Commit message guidelines

When making commits, we should stick to a fixed set of categories to our commit messages to get clearer logs and make it easier to track changes.

* feat: The new feature you're adding to a particular application
* fix: A bug fix
* style: Feature and updates related to styling
* refactor: Refactoring a specific section of the codebase
* test: Everything related to testing
* docs: Everything related to documentation
* build: Commits that affect build components like build tools, CICD-pipeline, dependencies, project version, ...
* chore: Regular code maintenance

Write your commit message in the imperative: "Fix bug" and not "Fixed bug"
or "Fixes bug." <br> This convention matches up with commit messages generated
by commands like git merge and git revert.

Example 1 <br>
`feat: setup express server`

Example 2 <br>
`test: add unit-test for app.ts`

Further reading/reference <br>
https://www.freecodecamp.org/news/writing-good-commit-messages-a-practical-guide/