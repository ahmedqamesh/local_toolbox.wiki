## *Start a new git directory*
<pre><code>mkdir git
sudo apt-get install git</code></pre>
## *create A new git repository*
1. At the top right of any "[Github](https://github.com/)":page, you should see a '+' icon. Click that, then select *"New Repository":https://github.com/new*. 
2. Give your repository a name--ideally the same name as your local project. If I'm building a travel application, its folder will be called *'travel-app'* on my computer, and *'travel-app'* will be the Github repository name as well.
3. Click 'Create Repository'. The next screen you see will be important, so don't close it.
4. Connect your local project folder to your empty folder/repository on Github.
The screen you should be seeing now on Github is titled *'Quick setup — if you’ve done this kind of thing before'*.
5. Copy the link in the input right beneath the title, it should look something like this: https://github.com/ahmedqamesh/travel-app.git This is the web address that your local folder will use to push its contents to the remote folder on Github.
6. *Clone a project from github*
<pre><code>git clone master https://github.com/ahmedqamesh/travel-app.git </code></pre>
7. Go back to your project in the terminal/command line.
8. In your terminal/command line, type <pre><code>git remote add origin [copied web address]</code></pre>*Example*: git remote add origin https://github.com/ahmedqamesh/travel-app.git
9. Push your branch to Github:<pre><code>git push origin master</code></pre>
10. Go back to the folder/repository screen on Github that you just left, and refresh it. The title 'Quick setup — if you’ve done this kind of thing before' should disappear, and you should see your files there.

## *Commit updates to your project*
1. write any code inside your Repo.
2. From *Terminal*<pre><code>git status # to see the changes
git add -A # will add all the changes
git commit # to write your comment
git push # push to the origin</code></pre>From *Eclipse*
3. Git staging >> Commit message.
4. Team >> push to upstram.
5. *Permanently authenticating with Git repositories*
6. Run following command to enable credential caching:<pre><code>git config credential.helper store
git push
Username for 'https://github.com': <USERNAME>
Password for 'https://USERNAME@github.com': <PASSWORD>
</code></pre>
## *Create a New Branch*
1. you need at lease o have one commit in the master branch
2.  Create a new branch named *new_branch*<pre><code>git checkout -b new_branch </code></pre>This command will create the branch for you from your current branch and it will switch you to that branch in a single command.
3. To list the branches on your repository.<pre><code>git branch</code></pre>
4. In the future, any commit will go automatically to the new_branch

## *Merging and Branching*
To merge update from one branch [*Mybranch*] to the master branch, simply run:<pre><code>git checkout master ## Switch to branch 'master'
git merge Mybranch</code></pre>To merge update from one branch [*Master*] to the [*development*] branch, simply run:<pre><code>git fetch # so that your local repository gets all the new info from github.
git checkout development # Switch to branch 'development'
git merge origin/master -m "your comment" #Merge with the master
git push origin development # push updates
git checkout master # Switch to branch 'master' </code></pre>
## *Merging with conflict*
If there are two commits in two separate branches that make different edits to the same line of text<pre><code>git status #This will offer suggestions about what steps you should take next</code></pre>Then edit the changes you want to edit then<pre><code>git add -A
git commit -m "resolved conflict"</code></pre>
## *Moving Merge Requests from GitLab to GitHub* 
<pre><code>git remote add github <repo_url> && git push --mirror github && rm ~/.ssh/known_hosts </code></pre>
## *Create Personal Access Token on GitHub* 
From your GitHub account, go to Settings => Developer Settings => Personal Access Token => Generate New Token (Give your password) => Fillup the form => click Generate token => Copy the generated Token, it will be something like ghp_sFhFsSHhTzMDreGRLjmks4Tzuzgthdvfsrta

## *See a list of comments of last N commits*
<pre><code>git log --oneline -10</code></pre>
Check out to an older commit
<pre><code>git ckeckout 3e6bb80</code></pre>
Get back to the latest commit after checking out a previous commit
<pre><code>git checkout -</code></pre>

## *Git rebase* 
Rebase is one of two Git utilities that specializes in integrating changes from one branch onto another. 
simply run:<pre><code>git status #This will offer suggestions about what steps you should take next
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
git rebase --continue</code></pre>
## Git Tools - Submodules
Follow this twiki [Git Tools - Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
##*Problems:*
### **Problem 1**: Force Overwriting local files with the remote files*
1.  Use the <code>git fetch</code> to download the latest from remote without trying to merge or rebase anything<pre><code>git fetch --all</code></pre>
2. Use the <code>git reset</code> to reset the master branch to what you just fetched.
For this you have two options:
Either to reset to the master: <pre><code>git reset --hard origin/master</code></pre>OR to reset to some other branch:<code>git reset --hard origin/<branch_name></code>
The<code>--hard option</code> changes all the files in your working tree to match the files in<code>origin/master</code>

### **Problem 2**: Copy a remote project into your own rep*
1. clone the project into your local machine
<pre><code>git clone master https://github.com/ahmedqamesh/MyWorkSpace.git </code></pre>
2. Remove a remote repository dependancy<pre><code>git remote rm origin</code></pre>

### **Problem 3**: If it is the last commit this is very straight forward*.
Simply run:
<pre><code>git reset HEAD</code></pre>

### *Problem 4:  Undo the most recent commit with the command*
<pre><code>git reset --soft HEAD~</code></pre>

### *Problem 5: git revert back to certain commit*
<pre><code>git reset --hard <your commit></code> </pre>
