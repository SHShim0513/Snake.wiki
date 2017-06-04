# Contents
* [Github Usage](#github-usage)
* [Git Usage](#git-usage)
* [Clean Code](#clean-code)
* [Add Function](#add-function)

***

# Github Usage

* [Issues](#issues)
* [MileStone](#milestone)
* [Wiki](#wiki)
* [Github Pages](#github-pages)
* [Pull requests](#pull-requests)

***

### Issues

![](https://github.com/Gomdoree/Snake/blob/master/img/issue.png)

* We create **duplicated named issues** to create new branch when previous issues is merged with master.
* Manage Issues with format like **[Category] Title**. 
* Assign '**Assignees**', '**Milestone**', '**Labels**' to each issues.
* You can see example in [here](https://github.com/Gomdoree/Snake/issues/14).

***

### MileStone
![](https://github.com/Gomdoree/Snake/blob/master/img/Milestone.png)

* We manage **Issues** with **Milestone**.    
* We assign one or more issues to Milestone. 

***

### Wiki
![](https://github.com/Gomdoree/Snake/blob/master/img/Wiki.png)

* We write two sub-Wiki :
    * Technical Wiki : Mainly about introducing Snake game **Algorithm**, **License** and **detailed Installation Guide**.    
      (Readme's Installation Guide is not detailed)    
    * Git Usage Wiki : Mainly about **how we did project**.

***

### Github Pages
![](https://github.com/Gomdoree/Snake/blob/master/img/homepage.png)

* We create homepage to introduce Snake Game.

* It can be accessable in main repository page :    

![](https://github.com/Gomdoree/Snake/blob/master/img/access_homepage.png)

***

### Pull requests
![](https://github.com/Gomdoree/Snake/blob/master/img/Pull_request_list.png)

* We manage Pull requests when branch is needed to merge.
* We Integrated naming [Issues]-[branch name]-[Pull requests].

***

# Git Usage
* [Merge Policy](#merge-policy)
* [Branch Name Policy](#branch-name-policy)
* [Commit message Policy](#commit-message-policy)
* [Merge Procedure Policy in Git](#merge-procedure-policy-in-git)

***

### Merge Policy
![](https://github.com/Gomdoree/Snake/blob/master/img/pull_request.png)

* We ruled Merge if **more than two team members should give emoticon** in Pull Request.
* Merge Master and Branch, then Push Master branch to remote resipotory.
* All Merge is done locally in git.

***

### Branch Name Policy
![](https://github.com/Gomdoree/Snake/blob/master/img/branch.png)

* We ruled Branch Name as **issue/issue_#num**
* You can see example in [here](https://github.com/Gomdoree/Snake/branches)

***

### Commit message Policy
![](https://github.com/Gomdoree/Snake/blob/master/img/commit.png)

* All commit messages naming **#issue** .
* You can see example in [here](https://github.com/Gomdoree/Snake/commits/master).

***

### Merge Procedure Policy in Git
![](https://github.com/Gomdoree/Snake/blob/master/img/commit_information.png)

* Above image is our Merge Log.
* We ruled to follow below Merge rule :    

    * Fetch & Merge -> Create new branch -> Modify some code -> Merge with Master -> Fetch & Merge -> Push

* We followed above rule almostly, but there are some exceptions. 

***

# Clean Code
* [Remove Duplicated Code](#remove-duplicated-code)
* [Remove 1 line 2 statements](#remove-1-line-2-statements)
* [Add Comments](#add-comments)

***

### Remove Duplicated Code
* We replace duplicated code into function
* You can see changes in [this milestone](https://github.com/Gomdoree/Snake/milestone/1) under the Issues/commits.

***

### Remove 1 line 2 statements
* We remove 1 line 2 statements
* You can see changes in [this milestone](https://github.com/Gomdoree/Snake/milestone/7) under the Issues/commits.

***

### Add Comments
* We add comments to code
* You can see changes in [this milestone](https://github.com/Gomdoree/Snake/milestone/10) under the Issues/commits.

***

# Add Function
* [Add Menu GUI](#add-menu-gui)
* [Modify Direction Key](#modify-direction-key)

***

### Add Menu GUI
![](https://s9.postimg.org/btz2jrpa7/menu.jpg)

* Implement Menu GUI, so you can select mode before game start.  
    * Before : Must change code to change mode.
    * After  : Before game start, can select the mode.

***

### Modify Direction Key
* We fix Direction Key 
    * Before : Can't move Snake when Caps Lock is on in manual mode.  
    * After  : Can move Snake when Caps Lock is on in manual mode.

***