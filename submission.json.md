1. Navigate to the main page of your GitHub repository and look for the display bar that specifies the time of the last commit and the number of commits. Then click on the part that specifies the number of commits.

![](https://github.com/cs327e-spring2023/WorkspaceForChen/blob/main/imgs/RepoPage.png)

2. You will be taken to a page that displays all the commits made to the repository. Look for the latest commit, which is the one displayed right at the top and click on the copy button. This will copy your commit ID to the clipboard. **Please make sure to click on the copy button shown below instead of copying the characters from the text box beside it. The text box beside the copy button just contains the first few characters of the commit ID and not the whole commit ID.**

![](https://github.com/cs327e-spring2023/WorkspaceForChen/blob/main/imgs/CopyButton.png)

4. Navigate to the Dashboard of your project on GCP and copy your project ID.

![](https://github.com/cs327e-spring2023/WorkspaceForChen/blob/main/imgs/project_id.png)

5. Next create a file named submission.json (or edit it if it already exists) and put the following in it:
```
{
     "commit-id":"[PASTE COMMIT ID HERE]",
     "project-id":"[PASTE PROJECT ID HERE]"
}
```
6. Save the file and upload it as your submission to the relevant Canvas Project assignment.