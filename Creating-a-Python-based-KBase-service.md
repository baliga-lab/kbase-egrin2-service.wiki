### Project layout

It seems that the only mandatory elements of the project structure are `Makefile`, `DEPENDENCIES` and the `service` directory, however, it is recommended to have a consistent directory layout in order to organize your project. This is a suggestion how we decided to structure the EGRIN2 project.

We also recommend to support the make targets as defined in the Makefile template, when possible since it helps improving consistency across KBase module projects.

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

```make
SERVICE_SPEC=<your service>.spec
SERVICE_NAME=<your service name>
SERVICE_PORT=<your service port>
SERVICE_DIR=$(SERVICE_NAME)
```

Depending on your project you might have to make adjustments and enhancements.

**`<Service>.spec`**

KBase services are defined in a platform independent way using an Interface Definition Language (IDL). The <Service>.spec file defines your services' data types and functions.

In order to compile the interface description, enter

```bash
$ make build-libs
```

**`service` directory**

The `service` directory provides a way for the KBase runtime to control your web service in a platform-independent way. The scripts `process.tt`, `start_service.tt` and `stop_service.tt` are template files that are used to generate the actual service scripts after invoking `make deploy`.

Depending on the implementation language you are using, `start_service.tt` and `stop_service.tt` should be changed. The default tool defined by the dev_container templates is starman, a PSGI server, since the default implementation language of KBase is Perl. Since we use Python, we use the uwsgi tool to start our service. Whatever you use, ensure that the tool is able to run your web service as a daemon and write the process id into a file so your service can be shut down.

### Tutorial: "Hello world" of KBase in Python (In progress)

This is a step-by-step tutorial for creating a minimal Flask-based KBase service without dependencies on other KBase modules, so to say the "Hello world" of KBase modules with Python. Install flask and its dependencies on your instance and write a small `service.py`:

```python
#!/usr/bin/env python
from flask import Flask, Response
import json

app = Flask(__name__)

@app.route('/')
def index():
    return Response(json.dumps({'msg': 'Hello world'}),
                    mimetype='application/json')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

### Building and testing your service

```bash
$ make deploy
```
Upon successful completion, the directory configured in the `TARGET` variable in `dev_container`'s top-level `Makefile` contains the entire runtime environment required to execute the service, including the `start_service` and `stop_service` scripts. The libraries of the services's dependencies are in `$TARGET/lib`, for python the top-level package is always `biokbase`.

Your service is located in `$TARGET/services/<your service>`. So:

```bash
cd $TARGET/services/myservice
./start_service
```

