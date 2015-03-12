### Introduction

This page describes the general guidelines for maintenance and development of this module.

### General Rules

  * The service skeleton (`*Impl.py`) should not contain the service logic, it is intended to delegate to the service implementation modules. Since the skeleton is frequently regenerated, we try to minimize application logic.