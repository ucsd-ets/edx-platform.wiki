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
$ git clone git@github.com:edx/devstack.git
```

Navigate into the devstack folder and run the following commands

```
$ cd devstack
$ export OPENEDX_RELEASE=hawthorn.master
$ make requirements
$ make dev.clone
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
