The Buffer class wraps around JavaScript [typed arrays](https://developer.mozilla.org/en/JavaScript_typed_arrays) to provide a few additional helper functions.

### Constructors
  * [new Buffer(data)](#constructor)
  * [allocate](#allocate)

### Properties
  * [length](#length)

### Methods
  * [copy](#copy)
  * [slice](#slice)
  * [toBlob](#toBlob)
  * [toBlobURL](#toBlobURL)

## Constructors

### <a name="constructor"/> new Buffer(data)
Creates a new `Buffer` with the specified typed array.

### <a name="allocate"/> Buffer.allocate(size)
Allocates a new empty `Buffer` of the specified size.

## Properties

### <a name="length"/> Buffer#length
A property that holds the size of the buffer.

## Methods

### <a name="copy"/> Buffer#copy()
Returns a new `Buffer` with a copy of the data in this buffer.

### <a name="slice"/> Buffer#slice(offset, length)
Returns a new `Buffer` starting at `offset` and ending at `offset + length`.  The returned buffer is backed by the same typed array in memory, so changes to the sliced buffer will be reflected in the original buffer and vise versa.  If you want a true sliced copy, call `buf.slice(offset, length).copy()`.

### <a name="toBlob"/> Buffer#toBlob()
Returns a [Blob](https://developer.mozilla.org/en/DOM/Blob) representation of the buffer using the `Blob` constructor and `BlobBuilder` as supported by the given browser.

### <a name="toBlobURL"/> Buffer#toBlobURL()
Returns a [Blob URL](https://developer.mozilla.org/en/DOM/window.URL.createObjectURL) to the buffer's contents, for linking to in an image tag, for example.