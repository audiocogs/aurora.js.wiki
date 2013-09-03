The `AV.Decoder` class is an abstract class that subclasses extend to implement actual audio decoding for various codecs (e.g. MP3, AAC, FLAC, etc.).  Decoders receive data from the [AV.Demuxer](Demuxer-Class-Reference) and implement the `readChunk` method to decode the audio data into Linear PCM to be passed to the audio hardware for playback, or other output destination.

When you implement your own decoders, remember to call `AV.Decoder.register(id, YourDecoder)` to register your decoder with the framework.

### Properties
  * [stream](#stream)
  * [bitstream](#bitstream)
  * [receivedFinalBuffer](#receivedFinalBuffer)

### Methods
  * [decode](#decode)
  * [seek](#seek)

### Methods To Implement
  * [setCookie](#setCookie)
  * [readChunk](#readChunk)

### Events
  * [data](#data)
  * [end](#end)
  * [error](#error)

### Registering and Finding
  * [register](#register)
  * [find](#find)

## Properties

### <a name="stream"/> AV.Decoder#stream
A [AV.Stream](Stream-Class-Reference) object containing the audio data.

### <a name="bitstream"/> AV.Decoder#bitstream
A [AV.Bitstream](Bitstream-Class-Reference) object containing the audio data.

### <a name="receivedFinalBuffer"/> AV.Decoder#receivedFinalBuffer
A boolean that keeps track of whether the decoder has been sent the final buffer from the [AV.Demuxer](Demuxer-Class-Reference) yet.

## Methods

### <a name="decode"/> AV.Decoder#decode()
This is the method called by higher levels of the framework (or you directly) to decode a packet.  It wraps around the decoder's [readChunk](#readChunk) method to handle errors, underflows, emitting data and end events, and keeping track of the decoder's state.

### <a name="seek"/> AV.Decoder#seek(timestamp)
The default implementation asks the demuxer to seek to the timestamp, and updates its underlying [stream](#stream).  Decoders can override for custom seeking behavior.  Returns the timestamp of the actual seek point it jumped to.

## Methods To Implement

### <a name="setCookie"/> AV.Decoder#setCookie(cookie)
This method is optional and is called when a 'cookie' event is emitted by the [AV.Demuxer](Demuxer-Class-Reference).  The cookie is passed as an [AV.Buffer](Buffer-Class-Reference) object.

### <a name="readChunk"/> AV.Decoder#readChunk()
`readChunk` is required, and is called by the framework whenever decoding is necessary.  `readChunk` is responsible for decoding the audio data found in the `stream` or `bitstream` and returning decoded audio packets as [Typed Arrays](https://developer.mozilla.org/en/JavaScript_typed_arrays).

If an error occurs during decoding, throw an error object (i.e. `new Error(message)`).

If not enough data is available, throw an `AV.UnderflowError` (this is automatically thrown by the builtin [Stream](Stream-Class-Reference) and [Bitstream](Bitstream-Class-Reference) classes, so you normally don't need to worry about underflows.

This method should not be called directly by your code, use the [decode](#decode) method.

## Events

### <a name="data"/> 'data', buffer
Decoded audio data is emitted as a [Typed Array](https://developer.mozilla.org/en/JavaScript_typed_arrays)

### <a name="end"/> 'end'
Emitted when the decoder has reached the end of its input.

### <a name="error"/> 'error', err
The `error` event is emitted whenever there is an error in the decoder.  If an error occurs, the entire decoding process halts.

## Registering and Finding

### <a name="register"/> AV.Decoder.register(id, decoder)
All `AV.Decoder` subclasses should be registered with the `AV.Decoder` class using this class method.  You can register your decoder for multiple ids if you know that different containers use different FOURCCs for the codec, for example.

### <a name="find"/> AV.Decoder.find(id)
Finds a registered decoder using the 4 (or less) character FOURCC code the decoder registered itself as.