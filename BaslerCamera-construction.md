## Issue building the BaslerCamera object

![Factory Class Diagram](https://raw.githubusercontent.com/srgblnch/python-pylon/firstApproach/doc/FactoryClassDiagram.png)

The previous image show how this module access the factory. For the records the object '_[Factory](https://github.com/srgblnch/python-pylon/blob/master/pylon/Factory.pyx)_' on the top-left side is a pure python implementation to give the user a unique interface to build things in the module.

This factory has an instance of a cython class _'[__CTlFactory](https://github.com/srgblnch/python-pylon/blob/master/pylon/pylon/TlFactory.pyx)'_, where is mixed python code with parts that will access C or C++ code. In fact, the this instance has itself an instance to the Pylon SDK class _'CTlFactory'_.

```python
>>> import pylon
>>> pylon.pylonversionstr()
    '2.3.3-1337'
>>> f = pylon.Factory(useCpp=False)
>>> f.nCameras
    2
>>> f.cameraList
    [20904100 (scA1000-30gm), 21714465 (acA1300-30gc)]
>>> c = f.getCameraBySerialNumber(21714465)
    RuntimeError: The attached Pylon Device is not of type IPylonGigEDevice! (/opt/pylon/include/pylon/gige/PylonGigEDeviceProxy.h:169)
```

The function call trace uses the call to _'CTlFactory.CreateDevice(CDeviceInfo devInfo)'_ to have an _'IPylonDevice'_ object. In the file '[pylon/pylon/TlFactory.pyx](https://github.com/srgblnch/python-pylon/blob/master/pylon/pylon/TlFactory.pyx)' is the wrapper for the SDK counterpart. As the factory has been flagged to not use the _'[pylon/include/CBuilder.h](https://github.com/srgblnch/python-pylon/blob/master/pylon/include/CBuilders.h)'_ functions. The exception comes from the call to _'[__CTlFactory.__CameraObjWithoutCBuilder(__IPylonGigEDevice pylonWrapper)](https://github.com/srgblnch/python-pylon/blob/master/pylon/pylon/TlFactory.pyx)'_ when it tries the _'CBaslerGigECamera.Attach(IPylonDevice*)'_.

Because of that, it has been introduced the _'[pylon/include/CBuilder.h](https://github.com/srgblnch/python-pylon/blob/master/pylon/include/CBuilders.h)'_. With it we expect to push down to pure C code. But the issue is still there. With extra-tracing, it has been saw that the previous object build, the _'IPylonGigEDevice'_ is not well build in pure C but in Cython it did. The call in _CBuilders_ to the dynamic cast transforms the pointer to the object to a NULL pointer.

There is an alternative, suggested blindly by Basler with not much information provided to them (I'm sorry), that is implemented as the function _'[_cppAlternativeBuildBaslerCamera( CTlFactory*, BaslerGigEDeviceInfo, CBaslerGigECamera* )](https://github.com/srgblnch/python-pylon/blob/master/pylon/include/CBuilders.h)'_ to use it, there is another flag in the _'Factory'_ object to be set. Even flagging to not use the C code in CBuilders, the alternative flag uses the mention function.

```python
>>> import pylon
>>> pylon.pylonversionstr()
    '2.3.3-1337'
>>> f = pylon.Factory(useCpp=False,alternative=True)
>>> f.nCameras
    2
>>> f.cameraList
    [20904100 (scA1000-30gm), 21714465 (acA1300-30gc)]
>>> c = f.getCameraBySerialNumber(21714465)
    RuntimeError: The attached Pylon Device is not of type IPylonGigEDevice! (/opt/pylon/include/pylon/gige/PylonGigEDeviceProxy.h:169)
```
And the exception is the same.

Besides that, as the cython IPylonDevice generation seems to work better (not returning a NULL pointer) than the pure C, the issue may come from before the CBaslerCamera object generation. Furthermore, the use of pure C to call _'CTlFactory.EnumerateDevices(DeviceInfoList)'_ returns correctly the number of elements (_2_) but the vector is not iterable (_empty()_ return true).

I thought it was the _'dynamic_cast<>'_ but neither. The _'CTlFactory.CreateDevice(CBaslerGigEDeviceInfo)'_ returns a NULL pointer. The wrapper to this _'[CBaslerGigEDeviceInfo](https://github.com/srgblnch/python-pylon/blob/master/pylon/pylon/gige/BaslerGigEDeviceInfo.pyx)'_, a cython object called _'__CBaslerGigEDeviceInfo'_ that has a reference to the SDK object can answer the information about the IP, MAC, etcetera (is what the _factory_ object uses when the ipList of macList is requested). But may doesn't work to create device.