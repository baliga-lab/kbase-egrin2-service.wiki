### 1. Logging into your KBase developer account.

It is assumed that you have requested and been assigned all required credentials as described in [here](wiki/Prerequisite:-Retrieving-your-KBase-development-credentials). The process is described from the perspective of a GNU Linux system using a standard Bourne shell variant like bash. Please consult your respective system's documentation for using within your environment.

On your computer, enter

`$ ssh -i <private-sshkey-file-path> <user>@login.kbase.us`

You will then be logged in to the KBase system, currently, a fresh user account will contain the file `KBASE.Dev-openrc.sh`, which prepares the Magellan environment. Please note that this script is to be executed in a Bourne shell variant.

```
$ source KBASE.Dev-openrc.sh
Enter Magellan password:
<Magellan password>
```

The Magellan system is mainly accessed using the `nova` command line front end, which allows the developer to control all aspects of server instances in a way that resembles Amazon EC2.