## 1. Developer account

[Register here](https://accounts.kbase.us) to obtain a KBase developer account. You also need to get in contact with the user administration staff to get you assigned to the KBase developer group.

## 2. OpenStack account

In addition, an OpenStack account is needed for developing services.
[Read these instructions](https://collab.mcs.anl.gov/display/MagellanDocs/Account+Setup) for obtaining the credentials and note that the documentation currently points to an invalid address for OpenStack login, the currently valid address is: https://havana.cloud.mcs.anl.gov/horizon/auth/login/

## 3. SSH keys

The KBase development environments works with SSH public key authentication, it is assumed that you know how to generate SSH key pairs (or look up the OpenSSH documentation, e.g. [here](http://www.openssh.com/)). The rest of the documentation assumes that the developer has created the keypairs and uploaded them to KBase and OpenStack.