
**Steps to follow before raising a Pull Request** 

* Preferably, rebase against the dev branch before making any changes.


* Assuming the development branch is Nuage_dev.


* Before committing to Nuage_dev, make sure you have an updated copy of this branch

 _git checkout Nuage_dev_

 _git pull origin Nuage_dev_


* Now, rebase your local branch against Nuage_dev

 _git checkout <your-branch>_

 _git pull origin <your-branch>_

 _git rebase Nuage_dev_


* If you want to squash multiple commits 

  _git merge-base <your-branch> Nuage_dev_


* The above command spits out a hash code

 _git rebase -i <hash-code>_


* Pick your commit (usually the first) and say s against the other commits
  Write a commit message deleting every other commit message

  _git push -f origin <your-branch>_  (after any rebase )


* On github raise a pull-request




