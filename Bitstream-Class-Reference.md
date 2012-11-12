The `AV.Bitstream` class wraps an [AV.Stream](Stream-Class-Reference) and adds methods to read data on an individual bit level.  It is commonly used by decoders in Aurora.

### Constructor
  * [new AV.Bitstream(stream)](#constructor)

### Properties
  * [bitPosition](#bitPosition) _(property)_

### Methods
  * [copy](#copy)
  * [offset](#offset)
  * [available](#available)
  * [advance](#advance)
  * [align](#align)
  * [read](#read)
  * [peek](#peek)
  * [readLSB](#readBig)
  * [peekLSB](#peekBig)

## Constructor

### <a name="constructor"/> new AV.Bitstream(stream)
Creates a `AV.Bitstream` with the given [AV.Stream](Stream-Class-Reference).

## Properties

### <a name="bitPosition"/> AV.Bitstream#bitPosition
The bit position within the current byte.

## Methods

### <a name="copy"/> AV.Bitstream#copy()
Returns a new `Bitstream` backed by the same data at the same bit position.

### <a name="offset"/> AV.Bitstream#offset()
Returns the current offset from the start of the stream in bits.

### <a name="available"/> AV.Bitstream#available(bits)
Returns whether or not the bitstream has the specified number of bits, as a boolean.

### <a name="advance"/> AV.Bitstream#advance(bits)
Advances the current bit offset by the specified number of bits. Advancing the bit stream also advances the backing [Stream](Stream-Class-Reference).

### <a name="align"/> AV.Bitstream#align()
Byte aligns the bitstream to the next available byte.

### <a name="read"/> AV.Bitstream#read(bits, signed)
Reads the specified number of bits from the bitstream, up to 40 bits, and advances the current bit position.  If `signed` is set to `true`, the bits are interpreted as a signed integer, otherwise they are interpreted as unsigned.

### <a name="peek"/> AV.Bitstream#peek(bits, signed)
Reads the specified number of bits from the bitstream, up to 40 bits, without advancing the bit position.  If `signed` is set to `true`, the bits are interpreted as a signed integer, otherwise they are interpreted as unsigned.

### <a name="readLSB"/> AV.Bitstream#readLSB(bits, signed)
Reads the specified number of bits from the bitstream in little endian word order, up to 40 bits, and advances the current bit position.  If `signed` is set to `true`, the bits are interpreted as a signed integer, otherwise they are interpreted as unsigned.

### <a name="peekLSB"/> AV.Bitstream#peekLSB(bits, signed)
Reads the specified number of bits from the bitstream in little endian word order, up to 40 bits, without advancing the bit position.  If `signed` is set to `true`, the bits are interpreted as a signed integer, otherwise they are interpreted as unsigned.