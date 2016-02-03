# Introduction

This server uses the visa library to provide access to the connected gpib devices. In order to function, it requires pyvisa along with a visa driver such as NI Visa. At the heart of the server is a looping call that scans for all available gpib devices. When a gpib device is connected or disconnected, the server sends out a named message indicating so. Each context connected to the server can communicate with one of the available devices.

# Version Tracking

## Version 1.12

* Fixed issue with instrument timeout being set in seconds instead of float

# Methods

### Class Functions
* initServer
* startRefreshing
* refreshDevices
* sendDeviceMessage
* initContext
* getDevice

### LabRAD Server Functions
* stopServer
* address
* timeout
* write
* read
* query
* list_devices
* refresh_devices

# Code Comments

Referring to the code in gpib_server.py, which can be found in Martinis Server.

### Initialization
```python
class GPIBBusServer(LabradServer):
    """Provides direct access to GPIB-enabled devices."""
    name = '%LABRADNODE% GPIB Bus'

    refreshInterval = 10
    defaultTimeout = 1.0 * units.s

    def initServer(self):
        self.devices = {}
        # start refreshing only after we have started serving
        # this ensures that we are added to the list of available
        # servers before we start sending messages
        callLater(0.1, self.startRefreshing)
```
1. When the GPIB Bus Server initializes, it defines the attribute **self.devices** to be an empty dictionary.
2. Then it calls the Twisted function **callLater(0.1 self.startRefreshing)** which, I assume, calls the method **.startRefreshing** after 0.1 seconds.  The **.startRefreshing** method simply calls another method, **self.refreshDevices()**.
3. The **.refreshDevices** method connects to pyvisa's resource manager (**visa.ResourceManager()**) by creating an instance.
4. The method then defines a list called **addresses** which is an array of numbers from 0 to N-1, where N-1 is the number of devices detected by pyvisa.
5. The method also then creates variables called **additions** and **deletions** as set() objects, which I presume represent the address indices for devices which have been connected and disconnected since the last refresh respectively.
6. This method begins a for loop in **additions**, searching the set for the strings 'GPIB', 'TCPIP', and 'USB".
7. If it finds one such string, it remembers the value, **addr**, and later assigns a variable **instr** to the pyvisa method **.get_instruments(addr)** with the value as the argument.
8. The method then assigns the value of **instr** to the element of **self.devices** with key **addr**.
9. After cycling through **additions**, the method cycles through **deletions** and removes entries of self.devices whose entries carry the elements of the **deletions** set.
```python
    def refreshDevices(self):
        """Refresh the list of known devices on this bus.

        Currently supported are GPIB devices and GPIB over USB.
        """
        try:
            rm = visa.ResourceManager()
            addresses = [str(x) for x in rm.list_resources()]
            additions = set(addresses) - set(self.devices.keys())
            deletions = set(self.devices.keys()) - set(addresses)
            for addr in additions:
                try:
                    if addr.startswith('GPIB'):
                        instName = addr
                    elif addr.startswith('TCPIP'):
                        instName = addr
                    elif addr.startswith('USB'):
                        instName = addr #+ '::INSTR'
                    else:
                        continue
                    instr = rm.get_instrument(instName)
                    instr.write_termination = ''
                    instr.clear()
                    if addr.endswith('SOCKET'):
                        instr.write_termination = '\n'
                    self.devices[addr] = instr
                    self.sendDeviceMessage('GPIB Device Connect', addr)
                except Exception, e:
                    print 'Failed to add ' + addr + ':' + str(e)
            for addr in deletions:
                del self.devices[addr]
                self.sendDeviceMessage('GPIB Device Disconnect', addr)
        except Exception, e:
            print 'Problem while refreshing devices:', str(e)
```
Having gone through examining the code, I believe that the **additions** and **deletions** are keys to be added or removed from the **self.devices** dictionary.  This is because the LabRAD server function **list_devices** defined in the GPIB Bus Server simply returns the value **self.devices.keys()**.  This implies that the keys in self.devices are the names and ID on the interfaces connected to the devices themselves, i.e. 'GPIB0'.

Apart from the initialization process, there is another method in the GPIB Bus Server called **.initContext**.  All it does is it assigns **c['timeout']** the value **self.defaultTimeout**, which is an attribute defined in the class definition.  **.initContext** does not get called anywhere in the server.

### Post-initialization

The dictionary, **c**, itself gets called and modified numerous times in the code.  Dictionary entries include 'addr' and 'timeout'.  When the user calls the LabRAD server function **address**, the function changes the 'addr' entry of **c** to be equal to whatever the user puts in.

All of the other LabRAD server functions seem to communicate with the device using the **.getDevice(c)** method followed by a **.write(data)**, **.read()**, etc.  The **.getDevice(c)** method returns an instance of **self.devices[c['addr']]**.  This must mean that the dictionary **self.devices** contain interface ID's as keys and objects with callable functions as the actual dictionary elements.  After a little bit of research, these objects are probably pyvisa Instrument objects.  The method **.read_raw()** in the code is a hint.
```python
    def getDevice(self, c):
        if 'addr' not in c:
            raise DeviceNotSelectedError("No GPIB address selected")
        if c['addr'] not in self.devices:
            raise Exception('Could not find device ' + c['addr'])
        instr = self.devices[c['addr']]
        return instr 

    @setting(4, n_bytes='w', returns='s')
    def read(self, c, n_bytes=None):
        time.sleep(0.1)
        """Read from the GPIB bus.

        If specified, reads only the given number of bytes.
        Otherwise, reads until the device stops sending.
        """
        instr = self.getDevice(c)
        if n_bytes is None:
            ans = instr.read_raw()
        else:
            ans = instr.read_raw(n_bytes)
        return str(ans).strip()
```