### Project layout

It seems that the only mandatory elements of the project structure are `Makefile`, `DEPENDENCIES` and the `service` directory, however, it is recommended to have a consistent directory layout in order to organize your project. This is a suggestion how we decided to structure the EGRIN2 project.

```
README.md or README
DEPENDENCIES
Makefile
<Service>.spec
service
  process.tt
  start_service.tt
  stop_service.tt
src
test
```

#### What do these files/directories contain ?

**`README`**

Document your project to make your user's lives easier.

**`DEPENDENCIES`**

This file contains a list of all modules this project depends on, e.g. if it depends on modules auth and jars, it would look like

```
auth
jars
```


**`Makefile`** 

`dev_container` contains a template directory that contains the file `module.Makefile`. This file defines a starting point for Makefiles within the KBase system. Copy the file to your project's root directory and change the following lines:

```
SERVICE_SPEC = <your service>.spec
SERVICE_NAME = <your service name>
SERVICE_PORT = <your service port>
```

Depending on your project you might have to make adjustments and enhancements.

**`<Service>.spec`**

KBase services are defined in a platform independent way using an Interface Definition Language (IDL). The <Service>.spec file defines your services' data types and functions.

In order to compile the interface description, enter

```
$ make build-libs
```

**`service` directory**


