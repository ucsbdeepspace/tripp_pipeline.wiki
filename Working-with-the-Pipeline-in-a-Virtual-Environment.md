# Creating a VENV
In order to work on the pipeline, you must now use a virtual environment, which helps you use your own private copy of the pipeline instead of the global one installed on starmaker. Run commands 1-9 to create a venv, and command 3 every time you start working.

`<venv>` is the file path to where you want to install the pipeline and work in.

1. `python3 -m venv <venv>`, which should populate the directory with a bunch of files.
2. `cd <venv>`
3. `source ./bin/activate`
4. `pip install --upgrade pip`
5. `pip install numpy`
6. `pip install setuptools_rust`
7. `git clone https://github.com/ucsbdeepspace/sdi_pipeline`
8. `pip install --editable ./sdi_pipeline`
9. If you see any errors, run the commands the errors suggest and retry the previous command until things work.
10. `which sdi` should show now show your local copy, you're good to go!

Speedrun
```
python3 -m venv ./venv
cd ./venv
source ./bin/activate
pip install --upgrade pip
pip install numpy
pip install setuptools_rust
git clone https://github.com/ucsbdeepspace/sdi_pipeline
pip install --editable ./sdi_pipeline
```

# Git Commands

After following the approve procedure, you are ready to use git commands to effectively collaborate. Note all of these commands should be ran in your git directory the /path/to/working/dir above.

## Switching Between Branches
1. `Git checkout -b <NAME>`, creates a new branch with the given name
2. `Git branch`, lists the branches available (This can also be used to delete or create branches with some arguments).
3. `Git checkout <NAME>`, switches to the name given as long as its one of the options from git branch (branches you have)   

## Checkout out remote branches/set-upstream
Placeholder, this is WIP

## Pushing changes
Git add
Git commit
Git push