# Introduction

The Switch Control GUI lets the user control the TTL channels of the [Pulser](https://github.com/djgorman/Haeffner-Lab-LabRAD-Tools/wiki/Pulser-Server).

# Configuration

The first time the client is launched, it will display all of the available TTL channels. The list of channels to display can be provided in the [Registry](https://github.com/djgorman/Haeffner-Lab-LabRAD-Tools/wiki/Registry-Server) in ```/Clients/Switch Control/display_channels```. The order of the displayed channels can also be changed there.

### Version Tracking

#### Version 1.0

Loads settings from the registry instead of a locally stored file. Please delete the separate configuration files.