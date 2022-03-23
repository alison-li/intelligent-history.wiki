## Plugin Structure

### Actions
These actions should only be enabled if the user has a project open and a file open. 
Ideally we would make it so that the actions are only available if the user has the file history tool window open or shown.
1) Simplify commits in file history by fading/de-emphasizing less important commits.
2) Interleave Jira issue information in file history. 

### Services
* Diff analyzer (?) - not sure if this should be a service but this would be for examining the diffs between each commit in a file history and determining which commits should be de-emphasized
* Jira issue fetcher - for retrieving Jira issue information (if available) for each commit in the file history

### Listeners
* History tool window listener:
  * make the actions available only if the tool window is open
  * if the tool window is closed, dispose the services and disable the actions?

### Settings
* Jira instance and login information