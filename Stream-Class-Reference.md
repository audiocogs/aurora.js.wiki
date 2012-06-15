The `Stream` class represents a stream of binary data backed by a BufferList.  `Stream`s handle the complexity of reading various types of values from a binary data stream for you, including issues regarding the native endianness of the platform.  `Stream`s are one of the most common pieces of code you will use when writing Aurora decoders.

### Constructors
  * [new Stream(list)](#constructor)
  * [Stream.fromBuffer](#fromBuffer)

### Properties
  * [offset](#offset)

### Methods
  * [copy](#copy)
  * [available](#available)
  * [remainingBytes](#remainingBytes)
  * [advance](#advance)
  * [readUInt8](#readUInt8)
  * [peekUInt8](#peekUInt8)
  * [readInt8](#readInt8)
  * [peekInt8](#peekInt8)
  * [readUInt16](#readUInt16)
  * [peekUInt16](#peekUInt16)
  * [readInt16](#readInt16)
  * [peekInt16](#peekInt16)
  * [readUInt24](#readUInt24)
  * [peekUInt24](#peekUInt24)
  * [readInt24](#readInt24)
  * [peekInt24](#peekInt24)
  * [readUInt32](#readUInt32)
  * [peekUInt32](#peekUInt32)
  * [readInt32](#readInt32)
  * [peekInt32](#peekInt32)
  * [readFloat32](#readFloat32)
  * [peekFloat32](#peekFloat32)
  * [readFloat64](#readFloat64)
  * [peekFloat64](#peekFloat64)
  * [readFloat80](#readFloat80)
  * [peekFloat80](#peekFloat80)
  * [readString](#readString)
  * [peekString](#peekString)
  * [readUTF8](#readUTF8)
  * [peekUTF8](#peekUTF8)
  * [readBuffer](#readBuffer)
  * [peekBuffer](#peekBuffer)
  * [readSingleBuffer](#readSingleBuffer)
  * [peekSingleBuffer](#peekSingleBuffer)

## Constructors

### <a name="constructor"/> new Stream(list)
Creates a new `Stream` with the specified `BufferList`.

### <a name="fromBuffer"/> Stream.fromBuffer(buffer)
Returns a new `Stream` with a new `BufferList` containing the specified buffer.

## Properties

### <a name="offset"/> Stream#offset
The current byte offset in the stream.

## Methods

### <a name="copy"/> Stream#copy()
Returns a new `Stream` backed by the same data at the same offset.

### <a name="available"/> Stream#available(bytes)
Returns whether the stream has the specified number of bytes available as a boolean.

### <a name="remainingBytes"/> Stream#remainingBytes()
Returns the number of remaining bytes in the stream.

### <a name="advance"/> Stream#advance(bytes)
Advances the current `offset` of the stream by the specified number of bytes, shifting buffers from the buffer list as necessary.

### <a name="readUInt8"/> Stream#readUInt8()
Returns an unsigned 8 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt8"/> Stream#peekUInt8(offset = 0)
Returns an unsigned 8 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt8"/> Stream#readInt8()
Returns a signed 8 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt8"/> Stream#peekInt8(offset = 0)
Returns a signed 8 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readUInt16"/> Stream#readUInt16()
Returns an unsigned 16 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt16"/> Stream#peekUInt16(offset = 0)
Returns an unsigned 16 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt16"/> Stream#readInt16()
Returns a signed 16 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt16"/> Stream#peekInt16(offset = 0)
Returns a signed 16 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readUInt24"/> Stream#readUInt24()
Returns an unsigned 24 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt24"/> Stream#peekUInt24(offset = 0)
Returns an unsigned 24 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt24"/> Stream#readInt24()
Returns a signed 24 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt24"/> Stream#peekInt24(offset = 0)
Returns a signed 24 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readUInt32"/> Stream#readUInt32()
Returns an unsigned 32 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt32"/> Stream#peekUInt32(offset = 0)
Returns an unsigned 32 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt32"/> Stream#readInt32()
Returns a signed 32 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt32"/> Stream#peekInt32(offset = 0)
Returns a signed 32 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readFloat32"/> Stream#readFloat32()
Returns a 32 bit floating point number at the current `offset` and advances `offset`.

### <a name="peekFloat32"/> Stream#peekFloat32(offset = 0)
Returns a 32 bit floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readFloat64"/> Stream#readFloat64()
Returns a 64 bit floating point number at the current `offset` and advances `offset`.

### <a name="peekFloat64"/> Stream#peekFloat64(offset = 0)
Returns a 64 bit floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readFloat80"/> Stream#readFloat80()
Returns an 80 bit extended floating point number at the current `offset` and advances `offset`.

### <a name="peekFloat80"/> Stream#peekFloat80(offset = 0)
Returns an 80 bit extended floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readString"/> Stream#readString(length)
Returns a string containing the specified number of ascii characters after the current `offset` and advances the current `offset`.

### <a name="peekString"/> Stream#peekString(offset, length)
Returns a string containing the specified number of ascii characters, starting at the specified number of bytes past the current `offset`, without advancing the current `offset`.

### <a name="readUTF8"/> Stream#readUTF8(length)
Returns a string containing the specified number of UTF8 characters after the current `offset` and advances the current `offset`.

### <a name="peekUTF8"/> Stream#peekUTF8(offset, length)
Returns a string containing the specified number of UTF8 characters, starting at the specified number of bytes past the current `offset`, without advancing the current `offset`.

### <a name="readBuffer"/> Stream#readBuffer(length)
Returns a new `Buffer` containing the specified number of bytes after the current `offset`.

### <a name="peekBuffer"/> Stream#peekBuffer(offset, length)
Returns a new `Buffer` of the specified length, starting at the specified number of bytes after the current `offset`.

### <a name="readSingleBuffer"/> Stream#readSingleBuffer(length)
Returns a new `Buffer` containing either `length` bytes or the number of remaining bytes in the current buffer after the current `offset`, whichever is smaller, and advances the current `offset`.

### <a name="peekSingleBuffer"/> Stream#peekSingleBuffer(length)
Returns a new `Buffer` containing either `length` bytes or the number of remaining bytes in the current buffer after the current `offset`, whichever is smaller, without advancing the current `offset`.