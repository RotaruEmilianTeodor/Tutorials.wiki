# GIT:

* First, install Git from https://git-scm.com/.
* Then, put the cmd folder from Git (which looks like that: C:\Program Files\Git\cmd) into the path variable from Windows.
* You can see the git version in cmd with: 

`Git --version`

* And you can update it directly in that cmd with:

`Git update - deprecated`

* Then going into our directory, open cmd and put: 

`git init `

* In order to see the status, in cmd put:

`git status`

* In order to include a new file from that folder into staging you can put in cmd:

`git add {file name}`

_What is Staging? Staging -> before the commit (so git can track that file)_

* In order to register in remote repository the updates you can put in cmd:

`git commit -m "{text}"`

* In order to see the modifications history in that repository put in cmd:

`git log`

* In order to add all files that are not tracked use in cmd:

`git add .`

* In order to restore some files that you accidentally removed from the folder use:

`git restore {file name} `

* In order to overlook some files in the repository, make a new file without name and with .gitignore and you can just edit with a text editor and add the files you want to be ignored.

* In order to ignore all files with a certain extension, insert in the `.gitignore file *.{extension}`

_Note: In .gitignore we call also add folders_

* In order to see all the branches you can put in cmd:

`git branch (master is the main one)`

* In order to add a branch you have to put in cmd: 

`git branch {branch name}`

* In order to switch between branches you can put: 

`git checkout {branch name}` 

* In order to create and switch to that branch you can put:

`git checkout -b {branch name} `

* In order to delete a branch you can put:

`git branch -d {branch name}`

* In order to merge the current branch with the master one (the main one) you have to put:

`git merge {current branch, not master branch}`

# GITHUB: 

* Create a repository.
* Follow the steps here (_image below_). 
![image](https://user-images.githubusercontent.com/72071709/232226031-04ef4b51-0710-4169-afc8-63c6a67beb0e.png)

* Always when you have a modification in the local, if you want to be in the remote you have to use:

`git push`

* Always when you have a modification in the remote, if you want to be in the local you have to use:

`git pull`

If you want to see in local if there are some modifications in remote, you can use: 

`git fetch` 

_Note: if there are modifications you can see some logs, if they are not, you are good._

* If you want to pull everything from a repository into your local one use: 

`git clone {URL}`
