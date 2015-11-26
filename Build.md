# Build python-pylon

## Introduction

There is one dependency for this package, that is not free software but freely available from the manufacturer's web, the [Pylon SDK](http://www.baslerweb.com/en/products/software). Under linux systems, this does the installation in the _/opt_ directory:
* Pylon 2.3.3-1337: _/opt/pylon_
* Pylon 3.2.1-0: _/opt/pylon3_
* Pylon 4.0.0-62: _/opt/pylon4_

Those are the Pylon version where this module is being use to develop.

In the sources there is a file called _env.sh_ that prepares the environment variables needed to have this module working. It should be complete and any issue with the environment configuration shall be considered a bug and fixed in this file. The default current pylon used here is the one with a major number _2_. To have the environment configured for another release, load it with a first argument '_pylon_' followed with the major number desired.

## Compilation

Having the Pylon SDK installed, this should be as easy as call the _setup.sh_ script. Yes, there is a setup.py but it needs the environment configured, and that's why the bash script was prepared.

A call to the command:
$ ./setup.sh
will build a _pylon.so_ file that will work with pylon 2. Use arguments like:
$ ./setup.sh pylon N
with N in [3,4] to have it for the newer pylons.

The call to install the module is not recommended at this level of the development. This is only a _proof of concept_ module and it could be better to adapt your PYTHONPATH on the console you use. Then a python console can be opened and:

```python
>>> import pylon
>>> pylon.pylonversionstr()
    '2.3.3-1337'
>>> pylon.pyversionstr()
    '0.0.0-0'
```

With other Pylon releases the returned number about it will be different. But the python binding has it's own version number apart from the sdk.
