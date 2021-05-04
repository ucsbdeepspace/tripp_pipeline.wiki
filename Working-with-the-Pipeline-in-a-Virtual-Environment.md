In order to work on the pipeline, you must now use a virtual environment, which helps you use your own private copy of the pipeline instead of the global one installed on starmaker. Run commands 1-n to create a venv, and command m every time you start working.

`working/dir` is a folder you want to install the pipeline in and work in.

1. `python3 -m venv /path/to/working/dir`, which should populate the directory with a bunch of files.
2. `cd /path/to/working/dir`
3. `source ./bin/activate`
4. `pip install --upgrade pip`
5. `git clone https://github.com/ucsbdeepspace/sdi_pipeline`
6. `pip install --editable ./sdi_pipeline`
7. If you see any errors, run the commands the errors suggest and retry the previous command until things work.
8. You're good to go!
9. `which sdi` should show you your local copy.