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

**Makefile** 

`dev_container` contains a template directory that contains the file `module.Makefile`. This file defines a starting point for Makefiles within the KBase system.