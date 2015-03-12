### Introduction

This page describes the general guidelines for maintenance and development of this module.

### General Rules

  * Avoid adding or modifying the project structure that is supported by `dev_container`'s Makefile and avoid adding custom targets when possible. Not only will this help users of our module, but will also minimize future changes in the KBase development environment.
  * The service skeleton (`*Impl.py`) should not contain the service logic, it is intended to delegate to the service implementation modules. Since the skeleton is frequently regenerated, we try to minimize application logic.
  * The service IDL should be comprehensively and consistently documented.