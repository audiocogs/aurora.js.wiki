An `AV.BufferList` is, as its name implies, a list of [AV.Buffer](Buffer-Class-Reference) objects.  It manages the current total length of the list and is used by the `Stream` class internally.  When using Aurora, you won't deal with `AV.BufferList`s directly very often.

### Constructor
  * [new AV.BufferList](#constructor)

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

### <a name="constructor"/> new AV.BufferList()
Creates a new `AV.BufferList` with no data.

## Properties

### <a name="availableBytes"/> AV.BufferList#availableBytes
The current total length of the buffer list.

### <a name="availableBuffers"/> AV.BufferList#availableBuffers
The number of buffers in the list.

### <a name="first"/> AV.BufferList#first
The first buffer in the list.

## Methods

### <a name="copy"/> AV.BufferList#copy()
Returns a copy of the buffer list with a shallow copy of the buffers. Modifying the buffers in the cloned `AV.BufferList` will modify the buffers in the original `BufferList`.

### <a name="push"/> AV.BufferList#push(buffer)
Adds a buffer to the end of the buffer list. Updates `availableBytes` and `availableBuffers`.

### <a name="unshift"/> AV.BufferList#unshift(buffer)
Adds a buffer to the beginning of the buffer list. Updates `availableBytes` and `availableBuffers`.

### <a name="shift"/> AV.BufferList#shift()
Removes and returns the first buffer in the list, updating `availableBytes` and `availableBuffers` accordingly.