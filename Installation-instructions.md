## Install and Configure LabRAD Manager

The latest version of the LabRAD Manager is included in this repository in the New Experiment folder. The LabRAD Manager can also be downloaded from [sourceforge](http://sourceforge.net/projects/labrad/files/LabRAD/). The Manager is a Windows executable that also runs on Mac and Linux under Wine. The first time the LabRAD Manager is launched, it will display a configuration window:

![Manager Settings](https://raw.githubusercontent.com/wiki/LabRAD/LabRAD/manager_settings.png)

The ``port`` number should be left as default. Check ``auto-run`` to start the Manager immediately upon launch. The ``password`` will be required to make a connection to the Manager. LabRAD is expected to run on a secure local network, so the password mostly servers to prevent unintended connections. The registry specifies the location for the directory database. All of the configuration settings may be edited at a later time by clicking the ``edit configuration`` button.

![Manager Running](https://raw.githubusercontent.com/wiki/LabRAD/LabRAD/manager_running.png)

The LabRAD Manager comes with a simple firewall that restricts connections from unknown ip addresses. The listed of trusted ip addresses is managed in the ``Show IP restrictions`` button.

### Install Registry Editor

* The latest version of a graphical utility to edit the registry is included in this repository. It is also available from LabRAD Modules [sourceforge](http://sourceforge.net/projects/labradmodules/). Similar to the Manager, it's a Windows utility than can run under Wine on other platforms.

## Install pylabrad

### Installation

We use pylabrad in order to write servers and clients in python. The instructions on how to install pylabrad are available on all of the platforms:
* [Kubuntu 12.04](Installation-pylabrad-Kubuntu-12.04)
* [Kubuntu 14.04](Installation-pylabrad-Kubuntu-14.04)
* [Mac OS X 10.8 Mountain Lion](Installation-Mountain-Lion)
* [Windows 7](Installation-Windows-7)

### First connection

To print out some basic information about the installation, do:

```python
import labrad
print (labrad.__version__, labrad.__revision__, labrad.__date__)
```
Note: this prints out the information about the changes of the \_\_init\_\_.py file, which may not be updated if a different file was modified.

Make the first connection. With the Manager running execute:
```python
import labrad
with labrad.connect() as cxn:
    print cxn
```
Printing the connection object should give the list of running LabRAD servers.

### Additional Tips

* Ipython shell provides tab completion for LabRAD servers and server settings. On Windows [pyreadline](https://pypi.python.org/pypi/pyreadline/2.0) package is required. Easiest to use pip or easy_install:
```
pip install pyreadline
```

##Environmental Variables

We can set environmental variables to specify how to connect to the Manager. 

* ``LABRADHOST`` specifies the address of the LabRAD Manager so that local servers and clients know where to connect. It may either be ``localhost`` if the Manager is running on the same machine, or the ip address of the computer where the manager is running.
* ``LABRADPASSWORD`` specifies the password to avoid retyping it every time we connect to the Manager.
* ``LABRADNODE`` is the meaningful name of the current machine, which will be seen by the Manager.
The port can also be specified with ``LABRADPORT``, but we only use the default. Changing the port will break Delphi-based Registry Editor.

### Windows 7

Navigate to ``Control Panel\System and Security\System``. Then add the variables with ``Advanced system settings->Environment variables``


### Ubuntu

These variables are added to ``/etc/environment/`` to make them global or to ``~/.pam_environment`` to make them specific to a given user. You may need to restart for these changes to take effect.

### Mac OS X 10.8 Mountain Lion

These variables are added to  ``/etc/launchd.conf`` in the form

    setenv NAME VALUE

[Back to Main Wiki](https://github.com/LabRAD/LabRAD/wiki)