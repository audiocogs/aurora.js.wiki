1. [Buffer](#buffer)
2. [BufferList](#bufferlist)
3. [Stream](#stream)

## <a name="buffer"/> Buffer

The Buffer class wraps around JavaScript [typed arrays](https://developer.mozilla.org/en/JavaScript_typed_arrays) to provide a few additional helper functions.

### new Buffer(data)
Creates a new `Buffer` with the specified typed array.

### Buffer.allocate(size)
Allocates a new empty `Buffer` of the specified size.

### Buffer#length
A property that holds the size of the buffer.

### Buffer#copy()
Returns a new `Buffer` with a copy of the data in this buffer.

### Buffer#slice(offset, length)
Returns a new `Buffer` starting at `offset` and ending at `offset + length`.  The returned buffer is backed by the same typed array in memory, so changes to the sliced buffer will be reflected in the original buffer and vise versa.  If you want a true sliced copy, call `buf.slice(offset, length).copy()`.

### Buffer#toBlob()
Returns a [Blob](https://developer.mozilla.org/en/DOM/Blob) representation of the buffer using the `Blob` constructor and `BlobBuilder` as supported by the given browser.

### Buffer#toBlobURL()
Returns a [Blob URL](https://developer.mozilla.org/en/DOM/window.URL.createObjectURL) to the buffer's contents, for linking to in an image tag, for example.

## <a name="bufferlist"/> BufferList

A `BufferList` is, as it's name implies, a list of `Buffer` objects.  It manages the current total length of the list and is used by the `Stream` class internally.  When using Aurora, you won't deal with `BufferList`s directly very often.

### new BufferList()
Creates a new `BufferList` with no data.

### BufferList#availableBytes
The current total length of the buffer list.

### BufferList#availableBuffers
The number of buffers in the list.

### BufferList#first
The first buffer in the list.

### BufferList#copy()
Returns a copy of the buffer list with a shallow copy of the buffers. Modifying the buffers in the cloned `BufferList` will modify the buffers in the original `BufferList`.

### BufferList#push(buffer)
Adds a buffer to the end of the buffer list. Updates `availableBytes` and `availableBuffers`.

### BufferList#unshift(buffer)
Adds a buffer to the beginning of the buffer list. Updates `availableBytes` and `availableBuffers`.

### BufferList#shift()
Removes and returns the first buffer in the list, updating `availableBytes` and `availableBuffers` accordingly.

## <a name="stream"/> Stream

The `Stream` class represents a stream of binary data backed by a BufferList.  `Stream`s handle the complexity of reading various types of values from a binary data stream for you, including issues regarding the native endianness of the platform.  `Stream`s are one of the most common pieces of code you will use when writing Aurora decoders.

### new Stream(list)
Creates a new `Stream` with the specified `BufferList`.

### Stream.fromBuffer(buffer)
Returns a new `Stream` with a new `BufferList` containing the specified buffer.

### Stream#offset
The current byte offset in the stream.

### Stream#copy()
Returns a new `Stream` backed by the same data at the same offset.

### Stream#available(bytes)
Returns whether the stream has the specified number of bytes available as a boolean.

### Stream#remainingBytes()
Returns the number of remaining bytes in the stream.

### Stream#advance(bytes)
Advances the current `offset` of the stream by the specified number of bytes, shifting buffers from the buffer list as necessary.

### Stream#readUInt8()
Returns an unsigned 8 bit integer at the current `offset` and advances `offset`.

### Stream#peekUInt8(offset = 0)
Returns an unsigned 8 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readInt8()
Returns a signed 8 bit integer at the current `offset` and advances `offset`.

### Stream#peekInt8(offset = 0)
Returns a signed 8 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readUInt16()
Returns an unsigned 16 bit integer at the current `offset` and advances `offset`.

### Stream#peekUInt16(offset = 0)
Returns an unsigned 16 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readInt16()
Returns a signed 16 bit integer at the current `offset` and advances `offset`.

### Stream#peekInt16(offset = 0)
Returns a signed 16 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readUInt24()
Returns an unsigned 24 bit integer at the current `offset` and advances `offset`.

### Stream#peekUInt24(offset = 0)
Returns an unsigned 24 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readInt24()
Returns a signed 24 bit integer at the current `offset` and advances `offset`.

### Stream#peekInt24(offset = 0)
Returns a signed 24 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readUInt32()
Returns an unsigned 32 bit integer at the current `offset` and advances `offset`.

### Stream#peekUInt32(offset = 0)
Returns an unsigned 32 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readInt32()
Returns a signed 32 bit integer at the current `offset` and advances `offset`.

### Stream#peekInt32(offset = 0)
Returns a signed 32 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readFloat32()
Returns a 32 bit floating point number at the current `offset` and advances `offset`.

### Stream#peekFloat32(offset = 0)
Returns a 32 bit floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readFloat64()
Returns a 64 bit floating point number at the current `offset` and advances `offset`.

### Stream#peekFloat64(offset = 0)
Returns a 64 bit floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readFloat80()
Returns an 80 bit extended floating point number at the current `offset` and advances `offset`.

### Stream#peekFloat80(offset = 0)
Returns an 80 bit extended floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### Stream#readString(length)
Returns a string containing the specified number of ascii characters after the current `offset` and advances the current `offset`.

### Stream#peekString(offset, length)
Returns a string containing the specified number of ascii characters, starting at the specified number of bytes past the current `offset`, without advancing the current `offset`.

### Stream#readUTF8(length)
Returns a string containing the specified number of UTF8 characters after the current `offset` and advances the current `offset`.

### Stream#peekString(offset, length)
Returns a string containing the specified number of UTF8 characters, starting at the specified number of bytes past the current `offset`, without advancing the current `offset`.

### Stream#readBuffer(length)
Returns a new `Buffer` containing the specified number of bytes after the current `offset`.

### Stream#peekBuffer(offset, length)
Returns a new `Buffer` of the specified length, starting at the specified number of bytes after the current `offset`.

### Stream#readSingleBuffer(length)
Returns a new `Buffer` containing either `length` bytes or the number of remaining bytes in the current buffer after the current `offset`, whichever is smaller, and advances the current `offset`.

### Stream#peekSingleBuffer(length)
Returns a new `Buffer` containing either `length` bytes or the number of remaining bytes in the current buffer after the current `offset`, whichever is smaller, without advancing the current `offset`.