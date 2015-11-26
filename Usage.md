# Using python-pylon

Once the module has been [[Build]] and the PYTHONPATH has the directory where the _pylon.so_ is, it can be imported from a python console or a python script.

```python
>>> import pylon
>>> factory = pylon.Factory()
>>> factory.nCameras
    3
>>> factory.cameraList
    [2NNNNNN0 (scA1000-30gm), 2NNNNNN1 (acA1300-30gc), 2NNNNNN3 (acA1300-30gc)]
>>> factory.cameraModels
    ['scA1000-30gm', 'acA1300-30gc']
>>> camera = factory.getCameraBySerialNumber(2NNNNNN1)
>>> camera.ipAddress
    'NNN.NNN.NNN.NNN'
>>> camera.isOpen
    False
>>> camera.Open()
>>> camera.isOpen
    True
```