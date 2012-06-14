1. [Buffer](#buffer)
2. [BufferList](#bufferlist)
3. [Stream](#stream)

## <a name="buffer"/> Buffer

The Buffer class wraps around JavaScript [typed arrays](https://developer.mozilla.org/en/JavaScript_typed_arrays) to provide a few additional helper functions.

### new Buffer(data)
Creates a new Buffer with the specified typed array

### Buffer.allocate(size)
Allocates a new empty buffer of the specified size

### Buffer#length
A property that holds the size of the buffer

### Buffer#copy()
Returns a new Buffer with a copy of the data in this buffer

### Buffer#slice(offset, length)
Returns a new Buffer starting at `offset` and ending at `offset + length`.  The returned buffer is backed by the same typed array in memory, so changes to the sliced buffer will be reflected in the original buffer and vise versa.  If you want a true sliced copy, call `buf.slice(offset, length).copy()`.

### Buffer#toBlob()
Returns a [Blob](https://developer.mozilla.org/en/DOM/Blob) representation of the buffer using the `Blob` constructor and `BlobBuilder` as supported by the given browser.

### Buffer#toBlobURL()
Returns a [Blob URL](https://developer.mozilla.org/en/DOM/window.URL.createObjectURL) to the buffer's contents, for linking to in an image tag, for example.

## <a name="bufferlist"/> BufferList

## <a name="stream"/> Stream

The Stream class represents a stream of binary data backed by a BufferList