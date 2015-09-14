### Introduction

This page describes the general guidelines for maintenance and development of this module. It is assumed that the developer has already obtained the required credentials to create instances in the Magellan OpenStack system and has set up a basic development environment. Please consult the relevant pages in this Wiki if this is not the case.

### General Philosophy

  * Avoid adding or modifying the project structure that is supported by `dev_container`'s Makefile and avoid adding custom targets when possible. Not only will this help users of our module, but will also minimize future changes in the KBase development environment.
  * The service skeleton (`*Impl.py`) should not contain the service logic, it is intended to delegate to the service implementation modules. Since the skeleton is frequently regenerated, we try to minimize application logic.
  * The service IDL should be comprehensively and consistently documented.
  * Keep configuration as simple as possible. `deploy.cfg` should be the only supported way to configure the service.

### Running the services

For debugging purposes, we often run the services directly on the command line rather than as a daemon. This simplifies restarts and diagnostics, in order to run these without stopping when the ssh connection breaks, we can run them in a virtual terminal. We recommend tmux over screen for security and usability reasons.

### Testing the services

When running your services on test instances, don't pass data from your local development machine to remote through unprivileged ports. Use a cloud instance to test instead. The possibility is high that you might get blocked automatically by the KBase firewall.