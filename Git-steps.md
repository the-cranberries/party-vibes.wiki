=> this might change... for now...

(on your_branch) git push origin test1
-> Everything up-to-date (or whatever message - sometimes need to git fetch)
(on your_branch) git checkout test1
(on test1 branch) git pull origin your_branch
-> copied all changes
(on test1 branch) git push origin test1
-> sending changes to Github
