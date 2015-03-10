### Starting from a snapshot

As we develop our system, the latest development state is captured in image snapshots, which also contains more up-to-date versions of the underlying Ubuntu system and git repositories. These snapshots will be named `baliga-<project>-<timestamp>` and can be viewed with `nova image-list | grep baliga`.

### Starting from a vanilla KBase image

kbase-image-v26 is an Ubuntu Linux system that has preinstalled development software, some of which is located under `/kb/runtime`. This is important to know since the KBase development system refers to a "bootstrapped system" in various of the components. This image represents a system that has already mostly been "bootstrapped" and based on this, the components of the development system that are available on [github](https://github.com/kbase), are installed.

```
$ git clone git@github.com:kbase/dev_container.git
$ mkdir mykb
```

**Note:** The dev_container's bootstrap script has a bug and hardcodes the deployment directory. In order to use our own deployment directory, we need to change the Makefile. Using your editor of choice, open `dev_container/Makefile` and edit the line

```
TARGET=~/mykb/deployment
```
This ensures that make deploy will write into the user directory and prevent permission issues.


```
$ cd dev_container/modules
$ git clone git@github.com:kbase/kb_seed.git
$ git clone git@github.com:kbase/kbapi_common.git
$ git clone git@github.com:kbase/typecomp.git
$ git clone git@github.com:kbase/auth.git
$ git clone git@github.com:kbase/jars.git
$ git clone git@github.com:kbase/idserver.git
$ cd ..
$ ./bootstrap /kb/runtime
```

This will set up the development environment and generate environment setup scripts.

**Note:**

You might encounter a Perl path issue, in order to prevent this, edit `user_env.sh` and make sure this line is set:

```
export KB_PERL_PATH=/home/ubuntu/dev_container/modules/typecomp/lib
```

If it is empty, building will result in the type compiler not being able to find its modules.

After this, type

```
$ make deploy
```