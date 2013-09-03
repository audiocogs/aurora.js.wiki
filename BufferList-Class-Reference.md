An `AV.BufferList` is, as its name implies, a list of [AV.Buffer](Buffer-Class-Reference) objects.  It manages the current total length of the list and is used by the `Stream` class internally.  When using Aurora, you won't deal with `AV.BufferList`s directly very often.

### Constructor
  * [new AV.BufferList](#constructor)

### Properties
  * [availableBytes](#availableBytes)
  * [availableBuffers](#availableBuffers)
  * [numBuffers](#numBuffers)
  * [first](#first)
  * [last](#last)

### Methods
  * [copy](#copy)
  * [append](#append)
  * [advance](#advance)
  * [rewind](#rewind)
  * [reset](#reset)

## Constructor

### <a name="constructor"/> new AV.BufferList()
Creates a new `AV.BufferList` with no data.

## Properties

### <a name="availableBytes"/> AV.BufferList#availableBytes
The current total length of the buffer list.

### <a name="availableBuffers"/> AV.BufferList#availableBuffers
The current number of buffers in the list.

### <a name="availableBuffers"/> AV.BufferList#availableBuffers
The total number of buffers in the list.

### <a name="first"/> AV.BufferList#first
The current first buffer in the list, or the head.

### <a name="first"/> AV.BufferList#first
The last buffer in the list, or the tail.

## Methods

### <a name="copy"/> AV.BufferList#copy()
Returns a copy of the buffer list with a shallow copy of the buffers. Modifying the buffers in the cloned `AV.BufferList` will modify the buffers in the original `BufferList`.

### <a name="append"/> AV.BufferList#append(buffer)
Adds a buffer to the end of the buffer list. Updates `availableBytes`, `availableBuffers`, and `numBuffers`.

### <a name="advance"/> AV.BufferList#advance()
Advances the buffer list by one buffer, shifting off `list.first` and replacing it with the next buffer in the list.  Returns a boolean indicating whether or not advancing was successful, e.g. if there was a buffer to advance to.

### <a name="rewind"/> AV.BufferList#rewind()
Rewinds the buffer list by one buffer, replacing `list.first` with the previous buffer in the list. Returns a boolean indicating whether or not rewinding was successful, e.g. if there was a buffer to rewind to.

### <a name="reset"/> AV.BufferList#reset()
Rewinds the buffer list to the beginning.