## GIT Collaborative Workflow:
Working on a Single Repository (No Forks):

### 1. Clone the Repository:
Clone the main repository to your local machine.

### 2. Sync with the Main Repository, Checkout the Main Branch:
This ensures you're working off the latest version.
```
git checkout main
```
### 3. Pull the Latest Changes:
Always pull the latest changes from the main branch before starting new work to avoid conflicts later.
```
git pull
```

### 4. Create a Feature Branch:
Always work on a new branch for each feature or module. This keeps work isolated and organized.
```
git checkout -b feature/FEATURE_NAME
```

### 5. Coding
Make your code changes. Remember to frequently commit your changes with meaningful commit messages.
```
git add .      #(or add your file seperately)
git commit -m "Detailed description of the changes made."
```

###  6. Push the Feature Branch to the Main Repository:
Once the feature is complete and tested locally, push your branch to the main repository.
```
git push -u origin feature/FEATURE_NAME
```

### 7. Create a Pull Request (PR)
7.1 Navigate to the Main Repository on GitHub

7.2 Initiate a Pull Request

7.3 Request Reviews by inviting reviewers

### 8. Code Review & Merging
8.1 Reviewing

8.2 Merging

8.3 Once the PR is approved, it gets merged into the main branch. 

### 9. Syncing Post-Merge, Checkout Main & Pull:
9.1 After your feature has been merged, or when any other feature is merged, ensure you sync your local main branch.
```
git checkout main
git pull
```

### 10. When having a merge conflict
10.1 Try to solve it locally, manually edit the file to fix the conflicting changes.

10.2 Commit again with the resolved changes.

10.3 Continue with the workflow.


