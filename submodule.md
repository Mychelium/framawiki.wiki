# help w/ git submodules !

#initial parent clone :
git clone --recurse-submodules https://github.com/Gradual-Quanta/framawiki.git

git submodule update --init --recursive
# or
git submodule foreach --recursive git submodule update --init

git push origin HEAD:master
