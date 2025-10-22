# git_practice

# this is the git practice project 
this includes the following activity or tasks
Task1: Branching & Merging
•	Initializing a new Git repo called git_practice.
•	Creating a new branch feature/login.
•	Adding a file login.sh and commiting changes.
•	Switch to main, create another file readme.md, and commit.
•	Merge feature/login into main.
•	Resolve any merge conflicts if they occur.
•	Push all branches to GitHub.

# steps followed
--> create a repository on github and clone it to the local machine
    git clone https://github.com/darninidhi-2122/git_practice.git

--> create and switch to a new branch
    git checkout -b feature/login

--> add the login.sh file
    vi login.sh 
    isnide:#!/bin/bash
           echo "Welcome to login system!"
    make it executable: chmod +x login.sh

--> stage and commit the file login.sh
    git add login.sh
    git commit -m "Add login.sh script"

--> switch back to main branch
    git checkout main

--> add the project details into README.md file
    vi README.md
    git add README.md
    git commit -m "add README.md file"

--> merge the feature/login into main
    git merge feature/login

--> if merge conflict occurs manually make the changes in the respective files and then merge it again 

--> push all the branches to github
    git push -u origin main
    git push -u origin feature/login

--> end result
    Repo: git_practice

    Branches:
      main → has login.sh and readme.md
      feature/login → has login.sh only
      Merged successfully
      Both branches pushed to GitHub

