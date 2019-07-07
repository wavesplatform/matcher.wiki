An error is combined from three numbers:
* An object code. It encodes an object which an error is addressed to. 
  For example, it could be an _order_ (the code is **9**);
* A part code. It is a part of object. For example, the _fee_ with the **17** code;
* An error class. For example, the _notEnough_ with the **6** code;

An object and a part shares same codes and both called "entity".

The error's code formula is:
```
errorCode = (objectCode << 20) + (partCode << 8) + classCode
```

So, there are **11** bits for object's code (integers in JVM are signed), **12** bits for a part's code and **8** bits for a code of class.

You can extract any part from the error's code:
* `objectCode = (errorCode >> 20) & 0x7FF`
* `partCode = (errorCode >> 8) & 0xFFF`
* `classCode = errorCode & 0xFF`

See [[an auto-generated list of all errors|List-of-all-errors]].