### Introduction

The EGRIN2 service makes heavy use of the [AWE system](https://github.com/MG-RAST/AWE) in order to offload computation to a number of nodes. The KBase environment offers this system through a service interface. See the project's [github project](https://github.com/kbase/awe_service) for further information.

### Setting up the server for AWE and Shock

During development, we will run the EGRIN2, AWE and Shock services on the same host machine, while the AWE clients will run on separate machines. This reduces the effort of managing multiple instances and their software dependencies during development time.

Start your instance you want to run the server on. Ensure that

  * the instance's security groups allow at least ssh, and the AWE server's site and API ports, by default these are 7079 and 7080 (Shock is configured on 7078)
  * MongoDB is installed, since AWE will not start without a running MongoDB server
  * there is a working [dev_container environment](Setting-up-the-development-environment) in place

```bash
$ cd dev_container
$ mkdir bin  # only if it does not exist
$ cd modules
... checkout base dependencies
$ git clone git@github.com:kbase/awe_service.git
$ git clone git@github.com:kbase/shock_service.git
```

Ensure that the `dev_container` directory has a `bin` directory, the `awe_service` requires its existence for deployment. Part of the installation can also only be done with root access rights, since it requires write access to directories outside of the ubuntu user's home directory.

```bash
$ cd ..
$ sudo su
$ source user-env.sh
$ make
$ make deploy
$ logout
```

Starting AWE
```bash
$ cd $TARGET/services/awe_service  # your deployment directory
$ ./start_service
```

Starting Shock
```bash
$ sudo su
$ cd $TARGET/services/shock_service  # your deployment directory
$ ./start_service
```

### Setting up the client nodes

The steps are almost identical as in the server setup, but instead of `./start_service`, `./start_aweclient` is run. In the project's `deploy.cfg`, ensure that `server-url` is set to the the URL of the server node's IP address.

**Very important !!!**: The AWE client configuration restricts the commands that can be run with the setting `supported_apps` under the section `Client`. Make sure to either set this setting to `*` or add the commands that you want to invoke.


### cMonkey input data

cMonkey2 input data for individual runs is stored in Shock and their shock node ids are passed
to the individual runs
