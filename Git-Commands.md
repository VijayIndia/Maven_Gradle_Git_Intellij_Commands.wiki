**Git Input:**
|Task|Command|
|-|-|
|Get the project from github Remote Repository to local machine|git clone https://github.com/VijayIndia/HibernateMapping.git|
|Switch to newBranchName|git checkout newBranchName|
|Create a new branch from Cloned Repository customBranchName|git branch customBranchName|
|List of all branches|git branch|
|To rename a branch|git branch -m oldBranchName newBranchName|

**Git Output:**
|Task|Command|
|----|-------|
|Commit newly added files to github|git add Files/src/*,<br>git commit -m "DataSource Connection has  been added",<br>git push<br>|
|Commit removed files to github|git rm -r FolderName,<br>git commit -m "Recursively Deleting Folder and files in it",<br> git push|
|Check what files are added for commit|git status|
|To Revert a particular file from being commited|git checkout fileName|
|Check what files are committed|git log|
|Remove files added for commit|git reset|
|Previous Pull Corrupted Merge|git merge --abort|

**GitHub:**<br>
|Task|Reason|
|----|------|
|Raising PR request|1.Create New Pull Request, it will show the latest commits which needs to be merged.<br>|
