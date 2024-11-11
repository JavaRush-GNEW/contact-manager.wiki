# How to Contribute to the Contact Manager project - Guide

Welcome to the **Contact Manager** contributing guide.

This is a step-by-step guide to help you with the contribution process **from zero**. Here you will find instructions on:

* What you need to start contributing
* Plugins you need to install
* How to make a local copy of the project
* How to create branches and work with them
* How to submit pull requests
* How to manage issue status
* How to create new issues
* How to review others’ contributions

## What you need to start contributing
The first thing you need to do is make a clone of the project. By doing this, you 
1. Clone the project repository
2. In the IDE go to File - New... - Project from Version Control
3. Insert the project URL
4. Press "Clone"
In case of difficulties, check out this guide "How to clone project".
###Remember to Update your project before you start working on it. (Ctrl+T)
---
## What you need to start contributing
Here is the list of all plugins you need to install before working on project:
- [Codacy](https://plugins.jetbrains.com/plugin/23924-codacy)
- [Lombok](https://plugins.jetbrains.com/plugin/6317-lombok)
- [Google Java Format](https://plugins.jetbrains.com/plugin/8527-google-java-format)

### How to create a branch

> Note: It is important to create a separate branch for your changes. Do not push your contributions straight to the main branch.

1. Create a branch automatically through the GitHub issue.
2. Make changes in your branch.
3. Select the changed files you want to share to the project.
4. Write a message that sums up what you've done.
5. Select option "Commit and Push"
6. Create a pull request to have your changes merged into the main branch.

---
### How to create a pull request (PR)

PR is a crucial step of your contribution.
1. Go to GitHub.
1. Open a New Pull Request.
2. Select the branch you want to merge.
3. Check if the PR is linked in the issue.
4. Wait for other developers to review and merge your changes.
If you have any concerns, feel free to check out this guide:
 • Link to GitHub’s guide on creating a pull request. (https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)

---
### How to change the status of the ticket

0. Go to Current Sprint.
1. Choose an issue (a ticket) that you want to resolve.
2. Read the description of the issue carefully.
3. Drag the issue from the "Ready" column to the "In progress" column.
4. Assign yourself to the issue.
5. Create a separate branch.
6. Work.

Pay close attention to the Acceptance Criteria (AC) on the very bottom of the issue.
Once you've finished working on the issue, use them as a checklist to finish your work.
7. Check if your work meets the Acceptance Criteria.
Now the ticket is ready to be submitted for review.
8. Commit and Push your changes.
9. Create the Pull Request for your branch.
10. Make sure your PR is included in your ticket.
11. Add comments if necessary.
12. Un-assign yourself!
13. Assign reviewers (here choose the whole group, so that 1 review from any person is enough to close your ticket).
> Anyone except you can review your ticket and merge your PR into the main branch.
Now go again to the Current Sprint view.
14. Drag your ticket from "In progress" to "Ready for review".
15. Wait.

---
### How to make a review

 • Explain the code review process and provide guidelines on how to give constructive feedback.
 • Link to resources on code review etiquette.
---
### Additional tips:
* Code style: use Ctrl+Alt+L to auto-format your files BEFORE pushing. 
* Also to Code style: In this project we've come to an agreement to use the Googled Java Code style. To keep up, download the plugin on your computer. Before pushing your changes, always format your file through Options - Maven - verify. This will give your code the united formatting style and run build tests at the same time.
* If you haven't contributed to GitHub projects yet, consider assigning yourself to tasks that have the "good first issue" label.