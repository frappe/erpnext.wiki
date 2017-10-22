#### These are the steps you should follow

1.	fork erpnext 
2.	```git config -e```
3.	This opens the .git/config file 
4.	Make sure your remote upstream fetch configs look something like this (by default get-app fetches only the develop branch)
5.	```
	[remote "upstream"]
	      url = https://github.com/frappe/erpnext
	      fetch = +refs/heads/develop:refs/remotes/upstream/develop
	      fetch = +refs/heads/agri-farm-erpnext:refs/remotes/upstream/agri-farm-erpnext
	[remote "origin"]
  	      url =	<your git repo> 
  	      fetch = +refs/heads/agri-farm-erpnext:refs/remotes/origin/agri-farm-erpnext```
		
6.	Perform a ```git fetch --all``` with your current working directory as ```frappe-bench/apps/erpnext```
7.	Now execute this to checkout 2 new branches agri-farm-erpnext and origin_agri
```
git checkout -b agri-farm-erpnext --track upstream/agri-farm-erpnext
git checkout -b origin_agri --track origin/agri-farm-erpnext
```
8.	Do a ```git branch -vv```
9.	Your current branch should be origin_agri
10.	Make your changes on this local branch + ```git add``` + ```git commit``` + ```git push origin HEAD:agri-farm-erpnext``` + Pull Req !!