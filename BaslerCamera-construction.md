## Issue building the BaslerCamera object

![Factory Class Diagram](https://raw.githubusercontent.com/srgblnch/python-pylon/master/doc/FactoryClassDiagram.png)

The previous image show how this module access the factory. For the records the object '_Factory_' on the top-left side is a pure python implementation to give the user a unique interface to build things in the module.

This factory has an instance of a cython class _'__CTlFactory'_, where is mixed python code with parts that will access C or C++ code. In fact, the this instance has itself an instance to the Pylon SDK class _'CTlFactory'_.

