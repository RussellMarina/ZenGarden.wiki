This should be the steps we take in order to make sure we have the latest updates before we begin our code.

## Pulling down from repository
The following are some steps that we should follow every time we begin a coding session:
1. In GitHub Desktop: click '**Fetch origin**' to check for any updated code that was pushed to the repository
     * If there is code that is pulled, then in Terminal/Command Prompt, run: _sass --watch style.scss:style.css_
     * Running this compiles your CSS and makes new _style.css_ and _style.css.map_ files

2. Begin your coding session

## Pushing to the repository
* When any significant changes are made, make sure your code is **tested** before pushing to the repository.
* When pushing to the repository, **UNCHECK** the following files in GitHub Desktop:
1. style.css
2. style.css.map

These are files that are created and updated when the CSS files are compiled.

When committing code to push to the repository, in GitHub Desktop:
1. (Required) Write a brief summary to your code [Example: Updating intro.scss & sidebar.scss]
2. (Optional, but a good idea) Write a Description that gives a bit more detail of what was added. This doesn't need to spell out EVERYTHING that was done, but should give a good overview of what was added/updated.