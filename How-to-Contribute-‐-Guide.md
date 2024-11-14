# How to Contribute to the Contact Manager project

Welcome to the **Contact Manager** contributing guide.

This is a **step-by-step guide** to help you with the contribution process **from zero**. Here you will find instructions on:

* What you need to know to start contributing
* How to clone (make a local copy of) the project
* Plugins you need to install
* How to work on tickets
* How to commit changes
* How to submit pull requests
* How to manage issue status
* How to create new issues
* How to review others’ contributions

---
## What you need to know to start contributing

Apart from the repository of the [Contact Manager](https://github.com/JavaRush-GNEW/contact-manager) project, there is the [Contact Manager Board](https://github.com/orgs/JavaRush-GNEW/projects/4/views/1) project.

This board is used as a tool to conveniently display all tasks.

Always open the _Current Sprint_ view to see all issues (tickets) of the current fortnight.

---
## 1. Clone the project

The first thing you need to do is make a clone of the project to your local IDE.
1. Copy the URL of the project: [Contact Manager](https://github.com/JavaRush-GNEW/contact-manager)
2. In IntelliJ IDEA select: _File -> New -> Project from Version Control..._
3. Insert the project URL
4. Press _Clone_
5. Generate GH token and login using this token. (Very important!)

> Note: Before working on the project, always remember to Update it. In IntelliJ IDEA select _Git -> Update Project..._
> You can also do it with the Ctrl+T shortcut.

Video tutorials: 
* [Cloning a repo and generating a token](https://www.loom.com/share/01e42a71d47c4a3fa48b9d44b3a57975?sid=94842327-39ef-442f-8c3f-5856f9bdbb26)
* [Step-by-Step Guide: Cloning a Git Project in IntelliJ IDEA 2023](https://www.youtube.com/watch?v=ILSQeAOK0gs)


---
## 2. Install necessary plugins

Here are links to all plugins you need to install before working on project:
- [Codacy](https://plugins.jetbrains.com/plugin/23924-codacy)
- [Lombok](https://plugins.jetbrains.com/plugin/6317-lombok)
- [Google Java Format](https://plugins.jetbrains.com/plugin/8527-google-java-format)

> Note: These plugins are already included as dependencies in the pom.xml file of the project. You just need to install them on your computer.

---
## 3. How to work on tickets

1. Go to the Current Sprint in the [Contact Manager Board](https://github.com/orgs/JavaRush-GNEW/projects/4/views/1)
2. Choose a ticket that you want to resolve (from _Ready_).
3. Drag the issue from _Ready_ to _In progress_.
4. Open the issue.
5. _Asignees_. Set yourself as an asignee of the ticket.
6. _Development_. Create a branch for this issue.
> Note: You can create a branch directly from your issue in GitHub. It will be named accordingly.
7. Resolve the issue according to its description and AC (acceptance criteria).
> Note: Once you've finished working on an issue, use the AC as a checklist to make sure your work meet the requirements.

---
## 4. How to commit changes

1. In the IDE, select _Git -> Commit..._
2. Checkmark the changed files that you want to commit
3. Write a comment briefly describing your changes
4. Select _Commit and Push..._

[YouTube: How to push Project from IntelliJ to GitHub](https://www.youtube.com/watch?v=HM6CawhRvVQ)

---
## 5. How to create a Pull Request

1. On GitHub, open the project.
2. Go to _Pull requests_
3. Select _New Pull Request_
4. Choose the branch you want to merge into main.
> Note: Make sure your PR is included in your ticket.

[GitHub’s guide on creating a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)

[YouTube: How to create a pull request in 4 min](https://www.youtube.com/watch?v=nCKdihvneS0)

---
## 6. Manage issue status

Your ticket needs to be reviewed by at least 1 person before your PR is merged in the main branch. Therefore, when making a PR, assign reviewers.
> Note: Choose the whole group as a reviewer, so that 1 review from any person is enough to close your ticket.

1. Unassign yourself from the ticket
2. Drag your ticket from _In progress_ to _Ready for review_.
> Note: Anyone except you can review your ticket and merge your PR into the main branch.

In the _Current Sprint_, you will be tracking tasks that are:
- backlogged,
- ready to be taken,
- in progress,
- ready for review,
- being reviewed,
- ready for release,
- done completely.

> Note: Each ticket goes through every state alternately.

---
## 7. How to create new tickets

1. In Github, open [Contact Manager Board](https://github.com/orgs/JavaRush-GNEW/projects/4/views/1).
2. Go to Backlog.
> Note : Backlog in GitHub is a collection of tasks or issues that are identified but not yet prioritized for immediate action. It serves as a holding area for ideas, feature requests, bug reports, or other tasks that the team may want to address in the future.
3. Add a new item by pressing on _+_ and click _Create new issue_.
4. Select the type of issue (e.g. _Gub report_, _Change Request_, _Feature Request_).
5. Describe thoroughly the changes you want to see in the project.
6. Add one or more acceptance criteria.
7. Optionally add:
- labels (e.g. _good first issue_, _enhancement_, _code_ etc.),
- asignees (or leave blank),
- size (_S_, _M_, _L_),
- a milestone,
- estimation (e.g. in hours),
- priority (from _P0_ to _P4_).

Additional info on tickets: [gwu-libraries.github.io - Tickets in Github](https://gwu-libraries.github.io/Tickets.html).

---
## 8. How to make a review

1. Choose an issue from _Ready for Review_.
2. Drag it to the _In Review_ column.
3. Open it and assign yourself.
4. Click on the pull request to start the review
> Note: PR should be attached to the issue. If it is not, you can navigate to the Pull Requests tab to find it.
5. Review the Code Changes in the _Files changed_ tab.
6. Add feedback (optional). You can leave comments on specific lines if needed.
7. When done, click _Review changes_ and choose either “Approve,” “Request changes,” or “Comment.”
8. Click _Submit Review_ to complete the review process.
9. Merge the PR into main.

---
## 9. How to merge a Pull Request into the main branch

Pull Requests are usually merged into the main branch after the review.

1. Click the _Merge pull request_ button near the bottom of the page.
2. Choose a merge method (typically _Create a merge commit_ for a standard merge).
3. Add an optional commit message, if needed.
4. Click _Confirm merge_ to finalize.
5. Delete the Branch (optional)

The tickets, that this PR is attached to, should now automatically be closed and can be found in the _Done_ column.

---
## Additional tips:

* If you haven't contributed to GitHub projects yet, consider assigning yourself to tasks that have the _good first issue_ label. Usually, they are small and easy tasks to get started with the project smoothly.
* Code style: before pushing changes, use Ctrl+Alt+L to auto-format your files.
* Also to Code style: The project uses Googled Java Format. Before pushing changes, always format your file in IntelliJ IDEA through _Maven -> contact-manager -> Lifecycle -> verify_. This will format your code and run build tests on it in one click.

## Links:
All links to project repositories and tutorials from this guide are collected here for your convenience:
- [Contact Manager](https://github.com/JavaRush-GNEW/contact-manager)
- [Contact Manager Board](https://github.com/orgs/JavaRush-GNEW/projects/4/views/1)
- [Step-by-Step Guide: Cloning a Git Project in IntelliJ IDEA 2023](https://www.youtube.com/watch?v=ILSQeAOK0gs)
- [Codacy plugin](https://plugins.jetbrains.com/plugin/23924-codacy)
- [Lombok plugin](https://plugins.jetbrains.com/plugin/6317-lombok)
- [Google Java Format plugin](https://plugins.jetbrains.com/plugin/8527-google-java-format)
- [YouTube: How to push Project from IntelliJ to GitHub](https://www.youtube.com/watch?v=HM6CawhRvVQ)
- [GitHub’s guide on creating a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)
- [YouTube: How to create a pull request in 4 min](https://www.youtube.com/watch?v=nCKdihvneS0)
- [gwu-libraries.github.io - Tickets in Github](https://gwu-libraries.github.io/Tickets.html)