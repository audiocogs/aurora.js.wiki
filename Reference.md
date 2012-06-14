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

A BufferList is, as it's name implies, a list of `Buffer` objects.  It manages the current total length of the list and is used by the `Stream` class internally.

### new BufferList()
Creates a new `BufferList` with no data.

### BufferList#availableBytes
The current total length of the buffer list

### BufferList#availableBuffers
The number of buffers in the list

### BufferList#first
The first buffer in the list

### BufferList#copy()
Returns a copy of the buffer list with a shallow copy of the buffers. Modifying the buffers in the cloned `BufferList` will modify the buffers in the original `BufferList`.

### BufferList#push(buffer)
Adds a buffer to the end of the buffer list. Updates `availableBytes` and `availableBuffers`.

### BufferList#unshift(buffer)
Adds a buffer to the beginning of the buffer list. Updates `availableBytes` and `availableBuffers`.

### BufferList#shift()
Removes and returns the first buffer in the list, updating `availableBytes` and `availableBuffers` accordingly.

## <a name="stream"/> Stream

The Stream class represents a stream of binary data backed by a BufferList