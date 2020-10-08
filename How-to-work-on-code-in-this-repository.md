* When working on any branch, pull often from dev to obtain the latest code and prevent merge conflicts in the future. 

How to pull the latest code from dev onto any branch:
1. `git checkout <BRANCH>`  **switch to whichever branch you want to work on (feat, enhance, docs, bug, or dev itself)**
2. `git fetch origin dev` **change the upstream to whichever branch you want to pull from (in this case, dev)**
3. `git pull` **pull the latest code from that branch**

A faster way to do the above:
1. `git checkout <BRANCH>`  
2. `git pull origin dev` **replace dev with whichever branch you want to pull the latest code from**