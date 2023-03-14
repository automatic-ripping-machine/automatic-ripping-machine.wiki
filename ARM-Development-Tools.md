## Overview
To support development of ARM, some of the more tedious and repetitious development tasks have been wrapped up into the ARM Development Tools. The developer tools (devtools) are designed to help out anyone contributing to ARM and save time when testing out any changes being made.

To run devtools, navigate to the arm devtools folder and run the python file, armdevtools.py.

_Note: if the file is not executable, run `chown u+x armdevtools.py`_

`cd devtools`

## Running devtools

The below extract shows the list of available commands devtools provides

```
./armdevtools.py -h
usage: armdevtools.py [-h] [-b B] [-dr DR] [-db_rem] [-qa] [-pr] [-v]

Automatic Ripping Machine Development Tool Scripts

options:
  -h, --help  show this help message and exit
  -b B        Name of the branch to move to, example -b v2_devel
  -dr DR      Docker rebuild post ARM code update. Requires docker run script path to run.
  -db_rem     Database tool - remove current arm.db file
  -qa         QA Checks - run Flake8 against ARM
  -pr         Actions to run prior to committing a PR against ARM on github
  -v          ARM Dev Tools Version
```

### [-h] Help

### [-b B] Git branch change

### [-dr DR] Docker Rebuild

### [-db_rem] Remove ARM Database

### [-qa] Run Flake8 Check
When a new commit is made against ARM, the [github workflows](https://github.com/automatic-ripping-machine/automatic-ripping-machine/tree/main/.github/workflows) are automatically run against the commit, to ensure the new codes quality and functionality. Running the QA check devtool command runs the same Flake8 check against the '/opt/arm' folder and files prior to commencing any commits and potentially failing the QA checks.
For more details of how Flake8 works can be found at [https://flake8.pycqa.org/en/latest/](https://flake8.pycqa.org/en/latest/).
Running the qa check executes the below command, and if all is good will return no results, as shown below.
`flake8 /opt/arm/arm --max-complexity=15 --max-line-length=120 --show-source --statistics`

```
./armdevtools.py -qa
INFO: Going to stop ARMUI - requesting sudo
INFO: ARM UI stopped    [Ok]
INFO: Running quality checks against ARM - /opt/arm
INFO: -------------------------------------
INFO: Executing: flake8 /opt/arm/arm --max-complexity=15 --max-line-length=120 --show-source --statistics
INFO: ARM QA check completed    [Ok]
INFO: Going to restart ARMUI - requesting sudo
INFO: ARM UI started    [Ok]
```

### [-pr] Pre-PR Actions
Executes a list of actions required to bring any ARM code up to scratch prior to raising a new PR.
Currently this runs:
- Update Git submodule (ARM dependencies)

```
./armdevtools.py -pr
INFO: Going to stop ARMUI - requesting sudo
INFO: ARM UI stopped    [Ok]
INFO: Running scripts to bring ARM up to date
INFO: -------------------------------------
INFO: Executing: cd .. & git submodule update --remote
remote: Enumerating objects: 7, done.
remote: Counting objects: 100% (7/7), done.
remote: Compressing objects: 100% (7/7), done.
remote: Total 7 (delta 2), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (7/7), 3.01 KiB | 770.00 KiB/s, done.
From https://github.com/automatic-ripping-machine/arm-dependencies
 * [new branch]      dependabot/pip/sqlalchemy-2.0.6 -> origin/dependabot/pip/sqlalchemy-2.0.6
   6caa6fb..8029c3e  main                            -> origin/main
Successfully rebased and updated detached HEAD.
Submodule path '../arm-dependencies': rebased into '8029c3ebbe0406d07cf09e277eb17f6978986ee1'
INFO: ARM submodule updated     [Ok]
INFO: Going to restart ARMUI - requesting sudo
INFO: ARM UI started    [Ok]
```

### [-v] Devtools version
Reports the current version of devtools
```
./armdevtools.py -v
armdevtools.py 0.2
```