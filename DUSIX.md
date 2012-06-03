## What is DUSIX

DUSIX is a module that abstracts common system calls, providing a single interface for Linux and Windows user space applications (Support for Linux/Windows kernel modules in planned in the future).

##  Bricklet architecture and operation

###  DUSIX bricklet concepts:

* Single interface.
* Complete code abstraction for the supported OS services.

### DUSIX components:

* include dir exposing DUSIX interface.
* src dir containing implementations for the different environments.
* src/test dir containing a sample application that tests the abstraction layer.

### Supported services:
* atomic operations.
* events.
* logger.
* memory.
* mutex.
* rmlock.
* threads.

_Important Note: Some modules expose only part of a functionality of a specific system service. This is a work in progress, we add more functionality when we find the need to._

## Source tree organization:

* src - source root dir.
    * linux - Linux specific code.
        * user - Linux user space specific code.
        * kernel - Linux kernel space specific code.
        * shared - Linux specific code, shared between user and kernel space.
    * windows - Windows specific code.
        * user - Windows user space specific code.
    * std - Code that relies on std libraries.
    * shared - code shared between all platforms.


## Integration and usage

Linux application:
* run make slib in dusix root dir.
* link your application to dusix.a. (needs -lrt and -lpthread flags.)

Windows Application:
* if using Visual Studio add VSDUSIX project to your solution.

_Alternatively, you can just add the dusix files to your build. Please refer to DUSIX_SOURCE file list in main makefile._

## Planned additions

* Add support for Linux/Windows Kernel