Session 1 Reflection:



a) Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation.



* Commit history is useful because it allows developers to track changes made to a software project over time. it helps developers identify when a bug was introduced and understand what changes were made before the problem occurred. For example, if an error appears after modifying a file, I can check my previous commits to identify which changes might have caused the problem. in my practical activity, I created commits such as "Add README for SCM evidence repository", "Add student name to README" and "Add .gitignore". These commits help me track and understand the development of my repository.



b) Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.



* Git is a version control tool installed on my computer that tracks changes and manages the history of my project. GitHub is an one platform that hosts Git repositories and provides collaboration features. In this activity, I used Git to manage my local scm-lab-evidence repository and record changes using commits. I also used GitHub to store my scm-lab-evidence repository online and complete the GitHub Skills exercise. Therefore, Git manages version control, while GitHub provides online storage and collaboration.

&#x20;

c) Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?



* Working on a separate branch reduces the risk of introducing incomplete or incorrect changes directly into the main branch. A pull request allows developers to review changes before merging them into the main branch. This helps identify mistakes, bugs or unwanted changes before they affect the main project. It also allows team members to discuss and check the changes before they become part of the main project.

&#x20;

d) Q4. State which of your commands changed only your computer and which changed GitHub.



* Commands such as git init, git add, git commit, git status, git diff, git log, git switch, git merge and git restore operated on my local computer. the git remote add command configured the connection to GitHub but did not upload any files. The git push command uploaded my local commits to GitHub, While git pull downloaded and integrated changed from GitHub into my local repository. Therefore, push and pull synchronized changes between my computer and GitHub.





Part 1: Git Concept Definitions



Term and Definition



* Repository: A project folder that contains files and records the history of changes made to them.



* Working Tree (working directory): The files and folders in a project that we can view and edit.



* Staging Area (index): An area where we select and prepare changes before saving them in a commit.



* Commit: A saved snapshot of changes in a repository with a message, author and date.



* Branch: A separate line of development that allows us to work on changes without directly affecting the main branch.



* Merge: The process of combining changes from one branch into another branch.



* Remote: A version of a repository stored on another server, such as GitHub.



* Push: Uploading local commits to a remote repository.



* Pull: Downloading and integrating changes from a remote repository into the local repository.



* Clone: Creating a local copy of an existing remote repository.



Method Used



* I completed this practical activity using Git Bash on Windows to practise version control and repository operations.

