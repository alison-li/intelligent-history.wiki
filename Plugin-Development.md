## Plugin Structure

### Actions
These actions should only be enabled if the user has a project open and a file open, even better if we can check in advance if the files have `git` history.
1) Simplify commits in file history by fading/de-emphasizing less important commits.
2) Interleave Jira issue information in file history. 

### Services
* Diff analyzer (?) - not sure if this should be a service but this would be for examining the diffs between each commit in a file history and determining which commits should be de-emphasized
* Jira issue fetcher - for retrieving Jira issue information (if available) for each commit in the file history

### Listeners
* History tool window listener - if the tool window is closed, then dispose the information provided by the services?