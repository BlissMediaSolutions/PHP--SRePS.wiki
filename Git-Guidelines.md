# Sprint 2 Git Guidelines
### Guidelines for using git

## Commits
Developers should be committing as often as possible. Commits can act as a way to backtrack through work when errors occur. The more often you commit, the easier it is to revert to functional code.
When you have completed a piece of work, a commit should be made. Commits should be made as often as possible, but refrain from committing incomplete work. Try and break down the overall task into smaller goals, use those goals as each as a portion of work commit.

Good commit messages provide a summary of the changes. A commit message should explain what was added, what was changed, and why it was done. It is generally accepted to use imperative present tense when writing commit messages but this is unnecessary; As long as commit messages remain consistent this is not an issue. 

_Suggestion: Using keywords such as “adds” and “changes” at the beginning of a commit._

## Branches

![Progressive-Stability Branching](https://raw.githubusercontent.com/wiki/BlissMediaSolutions/PHP--SRePS/resources/prog-stab-branching.png)
Progressive-stability branching

The master branch should be accepted as the completed product branch. A separate branch should be used for the development of the software, only being pulled into the master when the software is in a completed, shippable state.
All new branches should be made from the “develop” branch, where new tasks can be attempted and implemented. 

_Suggestion: When experimenting with new system/features, it is good practice to create another branch leading from the respective “topic” branch. This is a much more structured method of implementing possible ideas and makes reverting to old code a much cleaner process if need be._

Branch names should be easy to read, easy to type and easily identifiable. Lowercase should be exclusively used to make switching between branches easier, and hyphens should be used to split words. 
To make branches more identifiable, they should be tied to a “story type” as well as contain 2 to 3 words to describe the branch. A story type essentially labels each branch as being for either a feature, a bug, testing, etc. 

Template: **{story type}-{2 to 3 word description}**

Story Types;
* Feature - ft
* Bug - bg
* Testing - ts
* Maintenance - mt

Examples;
* ft-sales-page
* bg-product-php-class
* ts-angular-functions

## Merging
Once a feature, bug fix, etc. is complete we can request the branch be pulled into the development branch. Instead of approving the merge ourselves, merge requests should be handled by another developer. Merge requests should be announced in the slack channel, and developers should always be looking out for merge requests to close.

When closing a merge requests, it is your job to review the branch being committed to ensure that quality code is being merged. An in depth review of the code is not necessary, just a general overview to ensure coding conventions, file structure, etc. have been followed and consistently.


	
