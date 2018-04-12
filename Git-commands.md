### Create and Push
* New branch:
  * `git checkout -b HerokuDeployment`
  * `git push --set-upstream origin HerokuDeployment`
* Different branch name
  * `git push origin <local>:<remote dest>` (local can be HEAD)

### Delete branches
* (local) `git branch -d dev_refactor_controllers` (-D is --delete --force)
* (Remote) `git push origin --delete <branch>`
  * `git push origin :<branch_name>`

### Merge branch into single commit
* `Git checkout dest`
* `git merge --squash <branch>`
* `Git commit -m "…"`

**Merge options:**
* Don't commit: `--no-commit` or `--no-squash`
* Squash commit: `--squash`  (will not stop before merge)
* Change the message: `-m <msg>`

### Rename the last commit
* `git commit --amend -m "message"`
	
### rebase
* `git rebase -i HEAD~3`
* `git rebase -i <branch>`
* `git pull --rebase` [link](https://stackoverflow.com/questions/2472254/when-should-i-use-git-pull-rebase)
### Rename branch
* `git branch -m <newname>` - rename the current branch
* `git branch -m <oldname> <newname>` -  a branch while pointed to any branch, do:

### Tags:
**push**
* Single: `git push origin <tag_name>`
* all tags (not recommended): `git push --tags`

**remove tags**
* local: `git tag -d 12345`
* remote: `git push origin :refs/tags/12345`

### Remove ignored files from index
* `git rm -r --cached .env`
* `Git commit -a -m "…"`

### Logs
* `git reflog` 
* `git log -i --grep='share'`


Archive:
* You can delete the branch, but tag it first, so that it's history doesn't disappear. This way, the branch doesn't show up in the branch list, which should hopefully deter people from working on it, but the work won't be permanently erased (even after garbage collection is run). For instance, whenever I have a branch that has become irrelevant, but I'm not prepared to permanently delete it, I tag it as `archive/<branch-name>`.
* While on master or some other branch:
* `git tag archive/foo foo`
* `git branch -d foo`