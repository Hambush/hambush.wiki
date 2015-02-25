# Unofficial LabRAD Guide

This wiki is unofficial documentation of labrad with pylabrad by a couple of AMO groups.

Official documentation of [pylabrad](https://github.com/martinisgroup/pylabrad/wiki)

## Introduction 

[LabRAD](http://en.wikipedia.org/wiki/LabRAD) is an open source experimental control software developed by John Martinis [group](http://web.physics.ucsb.edu/~martinisgroup/software.shtml) at UCSB.  It was designed to be modular in order to scale well to deal with the complexity of modern quantum computing experiments. The software is broadly applicable beyond quantum computing efforts and is compatible with all major operating systems. This wiki is meant to provide a tutorial on how to use LabRAD and to facilitate sharing resources across all of the LabRAD users.

This LabRAD wiki is supported by the following labs:

* Hartmut Haeffner [Group](http://www.physics.berkeley.edu/research/haeffner/), UC Berkeley
* Wes Campbell [Group](http://campbellgroup.physics.ucla.edu/), UCLA
* Hidetoshi Katori Group, RIKEN, Japan

## Getting Started

* [What is LabRAD](wiki/What-is-labrad) 
* Follow the [installation instructions](wiki/Installation-instructions).
* Now that you have LabRAD, install some [servers and clients](wiki/NewExperiment)  that will allow storing data and plotting
* Complete the [tutorial](wiki/#tutorial) on how to interface with LabRAD and how to write LabRAD servers and clients.
* [Devices](wiki/Devices-with-Written-Servers) that are ready to use with LabRAD (i.e. servers have been written for these devices and are freely available)

## Tutorial

[Writing GUI Clients](wiki/Writing-Gui-Clients)

[The Node Server](wiki/Node-Server) for launching a collection of servers 

[How to use Units](wiki/Units-in-LabRAD)

[How to use Signals](wiki/Signals-in-LabRAD)

Learn more about the [LabRAD Manager](wiki/Labrad manager)

Learn more about the [LabRAD Registry](wiki/Labrad Registry)

[Testing LabRAD servers](wiki/Testing-LabRAD-Servers)

[Advanced Twisted Concepts](wiki/Advanced-Twisted)


##### Tutorials to be written:

* [Writing Basic LabRAD Servers](wiki/Writing-LabRAD-Servers)

* @setting, description for variables, upper/lower case

* @inlinecallbacks

* yield

* context

* how to write experiments

## Clients

[Drift Tracker Gui Client](wiki/Drift-Tracker-Gui-Client)

[Switch Control Client](wiki/Switch-Control-Gui-Client)

[DDS Control Client](wiki/DDS-Control-Gui-Client)

## Servers

#### [Device Servers](wiki/Devices-with-Written-Servers)
These are servers for devices from
companies, or in a few specific cases homebuilt scientific
equipment.

#### [Abstract Device Servers](wiki/Abstract-Device-Servers)
These are servers that are not associated with a specific
piece of hardware, but handle tasks such as loading initial
values, or running experiments, etc.



**GPIB Servers** 

Framework:
* GPIB Bus [Server](wiki/GPIB-bus-server)
* GPIB Device Manager



## Resources

This section provides a centralized collection of LabRAD and LabRAD related resources.

* You can read more about the LabRAD in [Ansmann's thesis] (http://web.physics.ucsb.edu/~martinisgroup/theses/Ansmann2009.pdf) 

#### Developer's code 
* [LabRAD manager repository](http://sourceforge.net/projects/labrad/?source=directory) 

* [pylabrad sourceforge](http://sourceforge.net/projects/pylabrad/?source=recommended) 

* [pylabrad git](https://github.com/martinisgroup/pylabrad)

* [LabRAD Modules](http://sourceforge.net/projects/labradmodules/?source=recommended)

* [LabRAD for Delphi](http://sourceforge.net/projects/labrad4delphi/?source=recommended).

#### Other resources

* [Twisted tutorial] (http://krondo.com/blog/?page_id=1327)

* [Git tutorial](http://git-scm.com/book) 