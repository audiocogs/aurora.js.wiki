The `AV.Stream` class represents a stream of binary data backed by a BufferList.  `Stream`s handle the complexity of reading various types of values from a binary data stream for you, including issues regarding the native endianness of the platform.  `Stream`s are one of the most common pieces of code you will use when writing Aurora decoders.

### Constructors
  * [new AV.Stream(list)](#constructor)
  * [AV.Stream.fromBuffer](#fromBuffer)

### Properties
  * [offset](#offset)

### Methods
  * [copy](#copy)
  * [available](#available)
  * [remainingBytes](#remainingBytes)
  * [advance](#advance)
  * [rewind](#rewind)
  * [seek](#seek)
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
  * [readBuffer](#readBuffer)
  * [peekBuffer](#peekBuffer)
  * [readSingleBuffer](#readSingleBuffer)
  * [peekSingleBuffer](#peekSingleBuffer)

## Constructors

### <a name="constructor"/> new AV.Stream(list)
Creates a new `AV.Stream` with the specified `AV.BufferList`.

### <a name="fromBuffer"/> AV.Stream.fromBuffer(buffer)
Returns a new `AV.Stream` with a new `AV.BufferList` containing the specified buffer.

## Properties

### <a name="offset"/> AV.Stream#offset
The current byte offset in the stream.

## Methods

### <a name="copy"/> AV.Stream#copy()
Returns a new `AV.Stream` backed by the same data at the same offset.

### <a name="available"/> AV.Stream#available(bytes)
Returns whether the stream has the specified number of bytes available as a boolean.

### <a name="remainingBytes"/> AV.Stream#remainingBytes()
Returns the number of remaining bytes in the stream.

### <a name="advance"/> AV.Stream#advance(bytes)
Advances the current `offset` of the stream by the specified number of bytes, advancing the buffer list as necessary.

### <a name="rewind"/> AV.Stream#rewind(bytes)
Rewinds the current `offset` of the stream by the specified number of bytes, rewinding the buffer list as necessary.

### <a name="seek"/> AV.Stream#seek(position)
Advances or rewinds the stream so that the `offset` is equal to the given `position`, updating the buffer list as necessary.

### <a name="readUInt8"/> AV.Stream#readUInt8()
Returns an unsigned 8 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt8"/> AV.Stream#peekUInt8(offset = 0)
Returns an unsigned 8 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt8"/> AV.Stream#readInt8()
Returns a signed 8 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt8"/> AV.Stream#peekInt8(offset = 0)
Returns a signed 8 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readUInt16"/> AV.Stream#readUInt16()
Returns an unsigned 16 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt16"/> AV.Stream#peekUInt16(offset = 0)
Returns an unsigned 16 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt16"/> AV.Stream#readInt16()
Returns a signed 16 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt16"/> AV.Stream#peekInt16(offset = 0)
Returns a signed 16 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readUInt24"/> AV.Stream#readUInt24()
Returns an unsigned 24 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt24"/> AV.Stream#peekUInt24(offset = 0)
Returns an unsigned 24 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt24"/> AV.Stream#readInt24()
Returns a signed 24 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt24"/> AV.Stream#peekInt24(offset = 0)
Returns a signed 24 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readUInt32"/> AV.Stream#readUInt32()
Returns an unsigned 32 bit integer at the current `offset` and advances `offset`.

### <a name="peekUInt32"/> AV.Stream#peekUInt32(offset = 0)
Returns an unsigned 32 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readInt32"/> AV.Stream#readInt32()
Returns a signed 32 bit integer at the current `offset` and advances `offset`.

### <a name="peekInt32"/> AV.Stream#peekInt32(offset = 0)
Returns a signed 32 bit integer the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readFloat32"/> AV.Stream#readFloat32()
Returns a 32 bit floating point number at the current `offset` and advances `offset`.

### <a name="peekFloat32"/> AV.Stream#peekFloat32(offset = 0)
Returns a 32 bit floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readFloat64"/> AV.Stream#readFloat64()
Returns a 64 bit floating point number at the current `offset` and advances `offset`.

### <a name="peekFloat64"/> AV.Stream#peekFloat64(offset = 0)
Returns a 64 bit floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readFloat80"/> AV.Stream#readFloat80()
Returns an 80 bit extended floating point number at the current `offset` and advances `offset`.

### <a name="peekFloat80"/> AV.Stream#peekFloat80(offset = 0)
Returns an 80 bit extended floating point number the specified number of bytes past the current `offset` without advancing the current `offset`.

### <a name="readString"/> AV.Stream#readString(length)
Returns a string containing the specified number of ascii characters after the current `offset` and advances the current `offset`.

### <a name="peekString"/> AV.Stream#peekString(offset, length)
Returns a string containing the specified number of ascii characters, starting at the specified number of bytes past the current `offset`, without advancing the current `offset`.

### <a name="readBuffer"/> AV.Stream#readBuffer(length, encoding = 'ascii')
Returns a new `AV.Buffer` containing the specified number of bytes after the current `offset`.  The string is read in the given encoding, which is `'ascii'` by default.  Allowable encodings are 'ascii', 'utf8', 'utf16-be', 'utf16-le', and 'utf16-bom'.

### <a name="peekBuffer"/> AV.Stream#peekBuffer(offset, length)
Returns a new `AV.Buffer` of the specified length, starting at the specified number of bytes after the current `offset`.  The string is read in the given encoding, which is `'ascii'` by default.  Allowable encodings are 'ascii', 'utf8', 'utf16-be', 'utf16-le', and 'utf16-bom'.

### <a name="readSingleBuffer"/> AV.Stream#readSingleBuffer(length)
Returns a new `AV.Buffer` containing either `length` bytes or the number of remaining bytes in the current buffer after the current `offset`, whichever is smaller, and advances the current `offset`.

### <a name="peekSingleBuffer"/> AV.Stream#peekSingleBuffer(length)
Returns a new `AV.Buffer` containing either `length` bytes or the number of remaining bytes in the current buffer after the current `offset`, whichever is smaller, without advancing the current `offset`.