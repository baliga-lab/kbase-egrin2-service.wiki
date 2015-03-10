### Project structure

KBase modules and services have the following general structure:

```
DEPENDENCIES
<Service>.spec
Makefile
README.md or README
src
test
```

#### Explanation

**DEPENDENCIES**

This file contains a list of all modules this project depends on, e.g. if it depends on modules auth and jars, it would look like

```
auth
jars
```


**Makefile** 

`dev_container` contains a template directory that contains the file `module.Makefile`. This file defines a starting point for Makefiles within the KBase system.