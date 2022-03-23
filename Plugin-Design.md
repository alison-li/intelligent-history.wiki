For recording development plan and other design decisions.

## Plugin Structure

### Actions
1) Simplify commits in file history by fading/de-emphasizing less important commits.
2) Interleave Jira issue information in file history. 

### Services
* Diff analyzer (?) - not sure if this should be a service but this would be for examining the diffs between each commit in a file history and determining which commits should be de-emphasized
* Jira issue fetcher - for retrieving Jira issue information (if available) for each commit in the file history

### Listeners
* History tool window listener - if the tool window is closed, then dispose the information provided by the services?