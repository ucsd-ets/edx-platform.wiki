# 

Our devstack is run on the hawthorn release of Open edX. It is divided into a number of Docker containers and they are managed using custom scripts and commands (courtesy of the edX team).

To run the Open edX devstack on your local machine please follow the instructions.

## Creating a proper environment.
Run the following commands to create the project directory in your $HOME directory.
```
$ mkdir arbisoft
$ cd arbisoft
```
Create the project virtualenv and activate it
```
$ virtualenv -p python2 ucsd
$ cd ucsd
$ source bin/activate
```
Create a dedicated folder for the project. It is recommended to place the project in the following folder such that it does not conflict with any other projects that you might currently have.
```
$ mkdir edx
$ cd edx
```
Now clone the git repo for edx devstack
```
$ git clone https://github.com/edx/devstack.git
```

Navigate into the devstack folder and run the following commands

```
$ cd devstack
$ export OPENEDX_RELEASE=hawthorn.master
$ make requirements
$ make dev.clone
```
Once all the repositories are cloned, navigate to `edx-platform` repo and set its remote to `ucsd-etc/edx-platform`
```
$ cd arbisoft/ucsd/edx/edx-platform
$ git remote set-url origin git@github.com:ucsd-ets/edx-platform.git
$ git fetch origin
$ git reset --hard origin/master
```
Run the following commands and verify their output. It should match the one listed.
```
$ git remote -v
origin	git@github.com:ucsd-ets/edx-platform.git (fetch)
origin	git@github.com:ucsd-ets/edx-platform.git (push)

$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```
After we have properly configured the repositories. We shall pull the corresponding docker images and provision them.
```
$ make pull
$ make dev.provision
```

Most of these commands will consume significant time and will download a lot of stuff before running. Once all are complete, run the following command to start Open edX

```
$ make dev.up
```
And run the following to stop it.
```
$ make stop
```
