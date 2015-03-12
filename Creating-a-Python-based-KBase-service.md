### Project layout

It seems that the only mandatory elements of the project structure are `Makefile`, `DEPENDENCIES` and the `service` directory, however, it is recommended to have a consistent directory layout in order to organize your project. This is a suggestion how we decided to structure the EGRIN2 project.

We also recommend to support the make targets as defined in the Makefile template, when possible since it helps improving consistency across KBase module projects.

```
README.md
DEPENDENCIES
Makefile
<Service>.spec
service
  process.tt
  start_service.tt
  stop_service.tt
  upstart.tt
lib
client-tests
script-tests
server-tests
deploy.cfg
```

#### What do these files/directories contain ?

**`README.md`**

Describe your project to make your user's lives easier.

**`DEPENDENCIES`**

This file contains a list of all modules this project depends on, e.g. if it depends on modules auth and jars, it would look like

```
auth
jars
```


**`Makefile`** 

`dev_container` contains a template directory that contains the file `module.Makefile`. This file defines a starting point for Makefiles within the KBase system. Copy the file to your project's root directory and change the following lines:

```make
SERVICE_SPEC=<your service>.spec
SERVICE_NAME=<your service name>
SERVICE_PORT=<your service port>
SERVICE_DIR=$(SERVICE_NAME)
```

Depending on your project you might have to make adjustments and enhancements.

**`<Service>.spec`**

KBase services are defined in a platform independent way using an Interface Definition Language (IDL). The <Service>.spec file defines your services' data types and functions.

**`service` directory**

The `service` directory provides a way for the KBase runtime to control your web service in a platform-independent way. The scripts `process.tt`, `start_service.tt`, `stop_service.tt` and `upstart.tt` are template files that are used to generate the actual service scripts after invoking `make deploy`.

Depending on the implementation language you are using, `start_service.tt` and `stop_service.tt` should be changed. The default tool defined by the dev_container templates is starman, a PSGI server, since the default implementation language of KBase is Perl. Since we use Python, we use the uwsgi tool to start our service. Whatever you use, ensure that the tool is able to run your web service as a daemon and write the process id into a file so your service can be shut down.

**`lib` directory**

The `build-libs` and `deploy` phase will write files into this directory, ensure that your .gitignore contains the files that you do not want to be under version control. In general, you only want your service skeleton and support logic here.

**`client-tests`, `scripts-tests` and `server-tests` directories**

Add your automated test suite here. The KBase build standard currently provides tests for the client library, the service and scripts.


**`deploy.cfg`**

This is a means of providing custom configuration to your service, e.g. service URLs, database credentials etc. This is a file in ini file format, you should provide section that is named like your service, during the deployment phase, this gets merged into a global deploy.cfg file and will be passed to your service.

### Writing your service

In general, start by defining the service in a service description file. KBase services are described using a platform independent description language (IDL).

```objective-c
module MyService {
  typedef string result_type;

  funcdef operation1(int arg) returns (result_type result);
};
```

Compile the service description:

**Note:** *It is assumed that you have successfully bootstrapped the `dev_container` environment sourced the `user-env.sh` in the `dev_container` top-level directory. Please see our tips how to [set up the development environment](wiki/Setting-up-the-development-environment) if you are not sure how to do so.*

```bash
$ make build-libs
```

This will result in the following files generated in `lib` (files relevant for Perl development were deliberately omitted):

```
MyServiceServer.py
MyServiceImpl.py
biokbase/myservice/Client.py
```

**`MyServiceServer.py`**

This is the entry point of your service, that establishes the service in the runtime environment. You can leave this file alone.

**`MyServiceImpl.py`**

This is the skeleton that the type compiler generated from the service specification. Use this file as a starting point and fill in the service logic.

**Note:** *In general, leave the comments created by the code generator in the skeleton code, and fill in the code in between the `#BEGIN...` and `#END...` sections, the code generator can then regenerate the skeleton without destroying your code.*

**`biokbase/myservice/Client.py`**

This is the module that Python client applications use to use your service. Leave this alone as well.


### Building and running your service

```bash
$ make deploy
```

Upon successful completion, the directory configured in the `TARGET` variable in `dev_container`'s top-level `Makefile` contains the entire runtime environment required to execute the service, including the `start_service` and `stop_service` scripts. The libraries of the services's dependencies are in `$TARGET/lib`, for python the top-level package is always `biokbase`.

Your service is located in `$TARGET/services/<your service>`. So:

```bash
cd $TARGET/services/myservice
./start_service
```

