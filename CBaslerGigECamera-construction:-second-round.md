There is a simple C code in the [repository](https://github.com/srgblnch/python-pylon/blob/master/test/ContructorTest.cpp). That code has a shell script to setup the environment and have a binary that uses the pylon given by parameters (pylon 2 by default, when no arguments are given).

## IPylonDevice

First step if to build the **IPylonDevice** object. This can be made with a code like:

```C
void BuildIPylonDevice(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice *pCamera)
{
  pCamera = _TlFactory->CreateDevice(devInfo);
}
```

Following a Basler suggestion received suggesting that the pointer is perhaps located in the stack, there is an alternative with a pointer to pointer:

```C
void BuildIPylonDevice(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice **pCamera)
{
  *pCamera = _TlFactory->CreateDevice(devInfo);
}
```

## CBaslerGigECamera

There are two main ways I think to build this object: using the constructor or doing an Attach later. Extending the previous code, with a simple pointer maner, the code is:

```C
void BuildCBaslerGigECameraUsingConstructor(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice *pCamera, CBaslerGigECamera *mCamera)
  pCamera = _TlFactory->CreateDevice(devInfo);
  mCamera = new CBaslerGigECamera(pCamera);
}
```

This produces the famous exception (using pylon 4.0.0.62):

> The attached Pylon Device is not of type IPylonGigEDevice! : LogicalErrorException thrown (file 'PylonGigEDeviceProxy.h', line 174)

Lets try another way:

```C
void BuildCBaslerGigECameraUsingConstructor(CTlFactory* _TlFactory, CDeviceInfo devInfo, IPylonDevice *pCamera, CBaslerGigECamera *mCamera)
  mCamera = new CBaslerGigECamera(_TlFactory->CreateDevice(devInfo));
  pCamera = mCamera->GetDevice();
}
```

But it doesn't and neither with the pointer to pointer alternative.