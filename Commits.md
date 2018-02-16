## About Commit Messages
Any software project is a collaborative project. It has at least two developers. 
Re-establishing the context of a piece of code is wasteful. We can't avoid it completely, so our efforts should go to reducing it to as small as possible. Commit messages can do exactly that and as a result, a commit message shows whether a developer is a good collaborator.

Good commit messages serve at least three important purposes:
* To speed up the reviewing process.
* To help us write a good release note.
* To help the future maintainers (it could be you!), say five years into the future, to find out why a particular change was made to the code or why a specific feature was added.

### Information in commit messages
* Describe why a change is being made.
* How does it address the issue?
* What effects does the patch have?
* Do not assume the reviewer understands what the original problem was.
* Do not assume the code is self-evident/self-documenting.
* Read the commit message to see if it hints at improved code structure.
* The first commit line is the most important.
* Describe any limitations of the current code.

### Rules for a great git commit message style
* Separate subject from body with a blank line
* Do not end the subject line with a period
* Capitalize the subject line and each paragraph
* Use the imperative mood in the subject line
* Wrap the body at 72 characters
* Use the body to explain what and why you have done something. In most cases, you can leave out details about how a change has been made.

### Closing Issues
In addition, any of these keywords can be used to close an issue via commit message:

`close, closes, closed, fixes, fixed`

The message MUST contain a string matching the following pattern: `KEYWORD #ISSUE`. For example: `close #1`. It is also possible to close several issues in the same commit: just repeat several time the pattern to close issues. For example, the following commit message: `add new quick sort algorithm, fixes #4, resolve #6, closed #12` would close, the issues 4, 6 & 12 of the project on which the commit would occur.

### Referencing Issues and Pull Requests
Just use the pattern `#NUMBER` in a commit message or in any comment on issues/PRs to make an html link reference to the item corresponding to `#NUMBER`.

 

