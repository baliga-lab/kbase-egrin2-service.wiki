### Logging into your KBase developer account.

It is assumed that you have requested and been assigned all required credentials as described in [here](wiki/Prerequisite:-Retrieving-your-KBase-development-credentials). The process is described from the perspective of a GNU Linux system using a standard Bourne shell variant like bash. Please consult your respective system's documentation for using within your environment.

On your computer, enter

`$ ssh -i <private-sshkey-file-path> <user>@login.kbase.us`

You will then be logged in to the KBase system, currently, a fresh user account will contain the file `KBASE.Dev-openrc.sh`, which prepares the Magellan environment. Please note that this script is to be executed in a Bourne shell variant.

```
$ source KBASE.Dev-openrc.sh
Please enter your OpenStack password:
<Magellan password>
```

The Magellan system is mainly accessed using the `nova` command line front end, which allows the developer to control all aspects of server instances in a way that resembles Amazon EC2.

If you have experience with EC2, the system features should be quite familiar. The available commands are  obtained using `nova help` and `nova help <command>` will give detailed information about each available command.

### Running an instance

You can start an instance using the command

```
$ nova boot --flavor <flavor-name> --image <image-id> --key-name <key-pair-name> --security-groups default,SSH <server-name>
```

The available flavors can be obtained using `nova flavor-list` and the available images are obtained with `nova image-list`, the latest KBase development images is currently `kbase-image-v26` which has id `eafe88bb-1c80-46cd-a590-55214f9479d2`.

This will start an instance with access to some frequently used ports. To see the instance's status, enter `nova show <server-name>`, which will also show the internal IP address of the instance to connect to.

Using
```
$ ssh -i <ssh-private-keyfile-path> <user>@<instance-ip>
```

you can log into your server instance.
