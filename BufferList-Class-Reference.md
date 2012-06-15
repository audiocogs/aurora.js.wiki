A `BufferList` is, as its name implies, a list of `Buffer` objects.  It manages the current total length of the list and is used by the `Stream` class internally.  When using Aurora, you won't deal with `BufferList`s directly very often.

### Constructor
  * [new BufferList](#constructor)

### Properties
  * [availableBytes](#availableBytes)
  * [availableBuffers](#availableBuffers)
  * [first](#first)

### Methods
  * [copy](#copy)
  * [push](#push)
  * [unshift](#unshift)
  * [shift](#shift)

## Constructor

### <a name="constructor"/> new BufferList()
Creates a new `BufferList` with no data.

## Properties

### <a name="availableBytes"/> BufferList#availableBytes
The current total length of the buffer list.

### <a name="availableBuffers"/> BufferList#availableBuffers
The number of buffers in the list.

### <a name="first"/> BufferList#first
The first buffer in the list.

## Methods

### <a name="copy"/> BufferList#copy()
Returns a copy of the buffer list with a shallow copy of the buffers. Modifying the buffers in the cloned `BufferList` will modify the buffers in the original `BufferList`.

### <a name="push"/> BufferList#push(buffer)
Adds a buffer to the end of the buffer list. Updates `availableBytes` and `availableBuffers`.

### <a name="unshift"/> BufferList#unshift(buffer)
Adds a buffer to the beginning of the buffer list. Updates `availableBytes` and `availableBuffers`.

### <a name="shift"/> BufferList#shift()
Removes and returns the first buffer in the list, updating `availableBytes` and `availableBuffers` accordingly.