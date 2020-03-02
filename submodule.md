# help w/ git submodules !

// initial parent clone :
git clone --recurse-submodules https://github.com/Gradual-Quanta/framawiki.git

git submodule update --init --recursive
//  or
git submodule foreach --recursive git submodule update --init

//  pushing a detached HEAD
git push origin HEAD:master
//  attaching a HEAD
git branch re-attached <commitid>
git checkout master
git merge re-attached
git rebase re-attached
git branch -d re-attached
git checkout re-attached

git checkout master
git reset --hard
git branch -d re-attached 

//  fatal: refusing to merge unrelated histories
git pull --allow-unrelated-histories origin master
git fetch
git reset --hard origin/master
