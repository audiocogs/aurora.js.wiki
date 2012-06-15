The `Bitstream` class wraps a [Stream](Stream-Class-Reference) and adds methods to read data on an individual bit level.  It is commonly used by decoders in Aurora.

### Constructor
  * [new Bitstream(stream)](#constructor)

### Properties
  * [bitPosition](#bitPosition) _(property)_

### Methods
  * [copy](#copy)
  * [offset](#offset)
  * [available](#available)
  * [advance](#advance)
  * [align](#align)
  * [readOne](#readOne)
  * [peekOne](#peekOne)
  * [readSmall](#readSmall)
  * [peekSmall](#peekSmall)
  * [read](#read)
  * [peek](#peek)
  * [readBig](#readBig)
  * [peekBig](#peekBig)

## Constructor

### <a name="constructor"/> new Bitstream(stream)
Creates a `Bitstream` with the given [Stream](Stream-Class-Reference).

## Properties

### <a name="bitPosition"/> Bitstream#bitPosition
The bit position within the current byte.

## Methods

### <a name="copy"/> Bitstream#copy()
Returns a new `Bitstream` backed by the same data at the same bit position.

### <a name="offset"/> Bitstream#offset()
Returns the current offset from the start of the stream in bits.

### <a name="available"/> Bitstream#available(bits)
Returns whether or not the bitstream has the specified number of bits, as a boolean.

### <a name="advance"/> Bitstream#advance(bits)
Advances the current bit offset by the specified number of bits. Advancing the bit stream also advances the backing [Stream](Stream-Class-Reference).

### <a name="align"/> Bitstream#align()
Byte aligns the bitstream to the next available byte.

### <a name="readOne"/> Bitstream#readOne()
Reads a single bit from the bitstream and advances the current bit position.

### <a name="peekOne"/> Bitstream#peekOne()
Reads a single bit from the bitstream without advancing the bit position.

### <a name="readSmall"/> Bitstream#readSmall(bits)
Reads the specified number of bits from the bitstream, up to 16 bits, and advances the current bit position.

### <a name="peekSmall"/> Bitstream#peekSmall(bits)
Reads the specified number of bits from the bitstream, up to 16 bits, without advancing the bit position.

### <a name="read"/> Bitstream#read(bits)
Reads the specified number of bits from the bitstream, up to 32 bits, and advances the current bit position.

### <a name="peek"/> Bitstream#peek(bits)
Reads the specified number of bits from the bitstream, up to 32 bits, without advancing the bit position.

### <a name="readBig"/> Bitstream#readBig(bits)
Reads the specified number of bits from the bitstream, up to 40 bits, and advances the current bit position.

### <a name="peekBig"/> Bitstream#peekBig(bits)
Reads the specified number of bits from the bitstream, up to 40 bits, without advancing the bit position.