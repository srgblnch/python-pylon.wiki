There is a simple C code in the [repository](https://github.com/srgblnch/python-pylon/blob/master/test/ContructorTest.cpp). That code has a shell script to setup the environment and have a binary that uses the pylon given by parameters (pylon 2 by default, when no arguments are given). It has been used with pylon 2.3.3-1337, 3.2.1-0000 and 4.0.0-62 under an OpenSuse 11.1 (64bits).

## IPylonDevice

First step if to build the **IPylonDevice** object. Following a Basler suggestion received (to avoid the pointer to be located in the stack) the construction uses a double pointer:

```C
void BuildIPylonDevice(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice **pCamera)
{
  *pCamera = _TlFactory->CreateDevice(devInfo);
}
```

## CBaslerGigECamera

There are two main ways I think to build this object: using the constructor or doing an Attach later. Extending the previous code:

```C
void BuildCBaslerGigECameraUsingConstructor(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice **pCamera, CBaslerGigECamera **mCamera)
  *pCamera = _TlFactory->CreateDevice(devInfo);
  *mCamera = new CBaslerGigECamera(*pCamera);
}
```

This produces the _famous_ exception (using pylon 4.0.0.62):

> The attached Pylon Device is not of type IPylonGigEDevice! : LogicalErrorException thrown (file 'PylonGigEDeviceProxy.h', line 174)

Lets try another way, first build the **CBaslerGigECamera** object using the factory and later use a getter to have the **IPylonDevice**:

```C
void BuildCBaslerGigECameraUsingConstructor(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice **pCamera, CBaslerGigECamera **mCamera)
  *mCamera = new CBaslerGigECamera(_TlFactory->CreateDevice(devInfo));
  *pCamera = (*mCamera)->GetDevice();
}
```

But it doesn't and neither with the pointer to pointer alternative.