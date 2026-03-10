# GITHUB_DEMO
HERE WE ARE LEARNING ABOUT HOW TO USE GIT &amp; GITHUB
# --------------------------------------------------------

1) create a git repository
2) open visual studio code
3) open terminal
4) check git version
    PS E:\github_demo> git --version
        git version 2.53.0.windows.1
5) create clone repo
    # PS E:\github_demo> git clone https://github.com/Hrushikesh254/GITHUB_DEMO.git
    Cloning into 'GITHUB_DEMO'...
    remote: Enumerating objects: 3, done.
    remote: Counting objects: 100% (3/3), done.
    remote: Compressing objects: 100% (2/2), done.
    remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
    Receiving objects: 100% (3/3), done.
    PS E:\github_demo>
6) cd --> change directory
     PS E:\github_demo> cd GITHUB_DEMO
     PS E:\github_demo\GITHUB_DEMO>
7) ls --> to see all the files inside our current directory
8) ls -a --> to see all the hidden files inside our current directory
    # if above commands are not working then use this commands
    # ls -Force 
    # Get-ChildItem -Force
9) git status --> to check changes/status in our github
10) add - adds new or changed files in your working directory to the git staging area.
    git add <file_name>
    # git add index.html
    it will shoe file name in green color means that file is added
11) git add . --> it  adds 
12) commit --> it is the record of change
    git commit -m "some message"
    git commit -m "Add new paragraph"

13) To show every added, changed, updated files/folders in github use below commands
    # push command
    push - upload local repo content to remote repo
        git push origin main

14) If files are already added in github but they are not in our local repository because of that git reject push so git tells us first of all remote the pull changes  
    git pull origin Master --allow-unrelated-histories

    Pull means fetching remote changes and merging them into the local branch.

    # git push origin Master   → push करण्याचा प्रयत्न
    # error (non-fast-forward)

    # git pull origin Master --allow-unrelated-histories
    # → GitHub code local मध्ये आणला

    # merge editor open झाला

    # git commit -m "merge completed"
    # → merge complete केला

    # git push origin Master
    # → code GitHub वर successfully गेला

15) init --> used to create a new git repo
    to leave from directory use 
    # cd .. 
    # mkdir --> make new directory

16) before push to new repo use this command first
    # git remote add origin <-link->
    # PS E:\github_demo\LocalRepo> git remote add origin https://github.com/Hrushikesh254/local_repo.git

    To verify remote
    # git remote -v

    To check branch
    # git branch 

    PS E:\github_demo\LocalRepo> git branch
    * master

    To rename branch
    # git branch -M main 

    PS E:\github_demo\LocalRepo> git branch
    * main

    # git push -u origin main
    -u means to set upstream
    means we are working on same branch in future also so after using this command at once then next time we can use 
    # git push
    only then our code will push on that branch.

17) after fix something in project then use this commands
    # git add .
    # git commit -m "Fixed Readme"
    # git push

18) WorkFlow 
    # local git 
        1) first create a repo in github
        2) clone that repo 
            2.1) make changes 
            2.2) add
            2.3) commit
            2.4) push 
    
    # Git Branches
    git branch          (to check branch)

    git branch -M main  (to rename branch)

    git checkout <- branch name ->  (to navigate another branch)

    git checkout -b <- new branch name ->  (to create new branch)
    # PS E:\github_demo\LocalRepo> git checkout -b feature1
    # Switched to a new branch 'feature1'

    git branch -d <- branch name ->  (to delete branch)

    # This is how we can change our branch

    PS E:\github_demo\LocalRepo> git checkout -b feature1
    Switched to a new branch 'feature1'
    
    PS E:\github_demo\LocalRepo> git branch
    * feature1
     main

    PS E:\github_demo\LocalRepo> git checkout main
    Switched to branch 'main'
    Your branch is up to date with 'origin/main'.

    PS E:\github_demo\LocalRepo> git branch
    feature1
    * main
    
    PS E:\github_demo\LocalRepo> git checkout feature1
    Switched to branch 'feature1'
    
    PS E:\github_demo\LocalRepo> git branch
    * feature1
      main

    PS E:\github_demo\LocalRepo> 

    # let we create a new branch
    PS E:\github_demo\LocalRepo> git checkout -b feature2
    Switched to a new branch 'feature2'

    PS E:\github_demo\LocalRepo> git branch 
    feature1
    * feature2
    main
    PS E:\github_demo\LocalRepo> 

    # Now we have a 3 branches but if i want to delete feature2 branch that time I can't delete that branch because to delete that branch I want to switch  to another branch then I can delete that branch 

    PS E:\github_demo\LocalRepo> git branch -d feature2
    error: cannot delete branch 'feature2' used by worktree at 'E:/github_demo/LocalRepo'
    PS E:\github_demo\LocalRepo> 

    # solution
    PS E:\github_demo\LocalRepo> git checkout main
    Switched to branch 'main'
    Your branch is up to date with 'origin/main'.
    
    PS E:\github_demo\LocalRepo> git branch
    feature1
    feature2
    * main
    
    PS E:\github_demo\LocalRepo> 

    # Now we have only 2 branch
    PS E:\github_demo\LocalRepo> git branch -d feature2
    Deleted branch feature2 (was 39fd970).
    
    PS E:\github_demo\LocalRepo> git branch
    feature1
    * main
<<<<<<< HEAD
    PS E:\github_demo\LocalRepo> 

19) If we switch in another branch then whatever the changes we make in last branch that will not be show in new branch.
    - means that code or whatever is it will be removed in new branch

# Merging code 
# Way 1 using command line
git diff <- branch name ->  (to compare commits, branches, files & more)

git merge <- branch name ->  (to merge 2 branches)

# way 2
Create a PR (Pull Request)

# Pull request 
It lets you tell others about changes you have pushed to a branch in a repository on GitHub
=======
    
    PS E:\github_demo\LocalRepo> 
    
19) If we switch in another branch then whatever the changes we make...
>>>>>>> feature1

