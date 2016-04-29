Preferably, rebase against the dev branch before making any changes.
Asssuming the dev branch is Nuage_dev

Before committing to Nuage_dev, make sure you have an updated copy of this branch
git checkout Nuage_dev
git pull origin Nuage_dev

Now, rebase your local branch against Nuage_dev
git checkout <your-branch>
git pull origin <your-branch>
git rebase Nuage_dev

If you want to squash multiple commits 
git merge-base <your-branch> Nuage_dev

The above command spits out a hash code
git rebase -i <hash-code>

Pick your commit (usually the first) and say s against the other commits
write a commit message deleting every other commit message

git push -f origin <your-branch>  (after any rebase )

On github raise a pull-request




