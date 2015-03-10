### Project structure

KBase modules and services have the following general structure:

```
README.md or README
DEPENDENCIES
Makefile
<Service>.spec
src
test
```

#### Explanation

**README**

Document your project to make your user's lives easier.

**DEPENDENCIES**

This file contains a list of all modules this project depends on, e.g. if it depends on modules auth and jars, it would look like

```
auth
jars
```


**Makefile** 

`dev_container` contains a template directory that contains the file `module.Makefile`. This file defines a starting point for Makefiles within the KBase system. Copy the file to your project's root directory and change the following lines:

```
SERVICE_SPEC = <your service>.spec
SERVICE_NAME = <your service name>
SERVICE_PORT = <your service port>
```

Depending on your project you might have to make adjustments and enhancements.

