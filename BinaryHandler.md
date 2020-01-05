# Remarks
Provides an API for converting data from/to a binary format.

* The API available via the `UniformDataOperator.Binary.BinaryHandler` static class.

# Examples
The following example converts a some object to a byte array and back.

#### C#
```
// Instiniating an object that will converted to the binary format.
var obj = new SomeObjectType();

// Converting to the byte array.
byte[] binaryData = BinaryHandler.ToByteArray(obj);

// Backward operation.
var restoredObject = BinaryHandler.FromByteArray<SomeObjectType>(binaryData);
```