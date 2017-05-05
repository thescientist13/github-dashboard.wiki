## GitHub Dashboard
![GitHub Dashboard](https://s3.amazonaws.com/hosted.thegreenhouse.io/oss-projects/github-dashboard/github-dashboard-v1.2.0.png)
GitHub Dashboard application (at present) is intended to be a simple aggregator of all GitHub repos you personally maintain or subscribe to (watching on GitHub) and view open issues and any assigned issues.  The features are pretty simple for now, but there are more [planned](https://github.com/thescientist13/github-dashboard/milestone/4) and we always welcome feature requests!  (and pull requests!)

## The Dashboard ("Home Page")
Essentially there is one "home" page (the dashboard view) the where a user can choose to view either the repos they are following (subscriptions), or their own repositories using the links on the left.  Following is the default option when starting the application.  User details are shown on the left.

### Navigation
A user can opt to view either their own repos (personal) or those that they are watching on GitHub (following / subscribed).    Clicking the link will change the display on the right appropriately.

### User Details
The user's avatar and username are displayed on the left.  This is pulled from the GitHub API.

### Following / Personal Repos
Although different sets of repositories pulled from GitHub, both function the same way.  
- The first 30 repos are pulled in from GitHub (GitHub API Limit) and then issues for each repo are fetched.  
- If on any issue or PR the user is an assignee, then the row is highlighted to indicate "attention"
- Clicking any repo will open a new browser window a load that repo
- If a user has more than 30 repos available, a "Load More" button will display at the bottom of the table, allowing the user to continuously load more repos / issues until the end has been reached.
- If the repository is a fork, a Git "branch" icon will appear to the right of the name. (v1.2.0)
- The organization / owner of the repository will be displayed before the repository name. (v1.2.0)

#### Filtering by repository name (v1.1.0)
At present, a search term can be input into the input field to filter the displayed repository list by repository name.  