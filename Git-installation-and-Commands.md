
Git Commands


Clone the project
git clone -b development https://gitlab.cern.ch/silab/bdaq53.git
cd bdaq53
git status
git lfs install
git lfs pull
git checkout tdc
git lfs install
git lfs pull
python setup.py develop

Pull updates to your project  from the main one
git checkout development	# (or tdc, tot) it depends on what you are looking for
git status
git fetch --all  
git pull  # Get pull update your branch which is tot_calibration
git reset --hard origin/development
git log
Commit your project**
git stash    # set local changes to currently remote branch
 git pull 
git status
git reset --hard origin/development # in case of divergence in git status
(git stash apply  #to Save local changes)
git log
git add -p bdaq53/yourfile 
git commit		# To enter your commit message
git push -u origin tdc


Problem 1:If it is the last commit this is very straight forward. Simply run:
git reset HEAD

Commit your project  from eclipse
Git staging 
Commit message
Team >> push to upstram
Rebase 
cd git/bdaq53/
git status
git pull development
git checkout development
 git pull
git status
git checkout tot_calibration
git pull
git rebase development
git mergetool
git rebase --continue
git mergetool
git rebase --continue
git mergetool
git rebase --continue
………………….
git push --force
git status
Commit your project to my own rep
Open Terminal.
Change the current working directory to your local project.
Initialize the local directory as a Git repository.
git init
	git commit -m "first commit"
	git remote add origin https://github.com/ahmedqamesh/json_merge.git
	git push -u origin master  (Your name on github is ahmedqamesh)

To get your work 
 git checkout tdc
