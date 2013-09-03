The `AV.Asset` class is responsible for managing all aspects of the decoding pipeline from source to decoder.  You can use the `AV.Asset` class to inspect information about an audio file, such as its format, metadata, and duration, as well as actually decode the file to raw linear PCM audio data.

### Constructors
  * [new AV.Asset](#constructor)
  * [fromURL](#fromURL)
  * [fromFile](#fromFile)
  * [fromBuffer](#fromBuffer)

### Properties
  * [buffered](#buffered)
  * [duration](#duration)
  * [format](#format)
  * [metadata](#metadata)
  * [active](#active)
  * [source](#source)
  * [demuxer](#demuxer)
  * [decoder](#decoder)

### Methods
  * [start](#start)
  * [stop](#stop)
  * [get](#get)
  * [decodeToBuffer](#decodeToBuffer)

### Events
  * [buffer](#buffer-event)
  * [format](#format-event)
  * [duration](#duration-event)
  * [metadata](#metadata-event)
  * [decodeStart](#decodeStart-event)
  * [data](#data-event)
  * [error](#error-event)

## Constructors

### <a name="constructor"/> new AV.Asset(source)
Creates an `AV.Asset` with the specified [AV.Source](Source-Interface-Reference).

### <a name="fromURL"/> Asset.fromURL(url)
Creates an `AV.Asset` with an `AV.HTTPSource` pointing to the specified url.

### <a name="fromFile"/> Asset.fromFile(file)
Creates an `AV.Asset` with a `AV.FileSource` pointing to the specified [File](https://developer.mozilla.org/en/DOM/File).

### <a name="fromBuffer"/> Asset.fromBuffer(buffer)
Creates an `AV.Asset` with an `AV.BufferSource` created from the specified buffer. `buffer` can be an [AV.Buffer](Buffer-Class-Reference), an `ArrayBuffer`, a typed array, a Node `Buffer`, or even an [AV.BufferList](BufferList-Class-Reference) for decoding sequences of buffers.

## Properties

### <a name="buffered"/> AV.Asset#buffered
The percentage of the audio file that has been buffered by the `source`.

### <a name="duration"/> AV.Asset#duration
The duration of the audio file in milliseconds.

### <a name="format"/> AV.Asset#format
The [format](Demuxer-Class-Reference#wiki-format) object describing the audio format as returned by the `demuxer`.

### <a name="metadata"/> AV.Asset#metadata
An object containing any metadata embedded in the audio file.

### <a name="active"/> AV.Asset#active
A boolean indicating whether the decoding pipeline is currently active.

### <a name="source"/> AV.Asset#source
The backing [AV.Source](Source-Interface-Reference) object for the asset.

### <a name="demuxer"/> AV.Asset#demuxer
The backing [AV.Demuxer](Demuxer-Class-Reference) object for the asset, or null if demuxing hasn't started yet.

### <a name="decoder"/> Asset#decoder
The backing [AV.Decoder](Decoder-Class-Reference) object for the asset, or null if decoding hasn't started yet.

## Methods

### <a name="start"/> AV.Asset#start()
Starts the decoding process of the asset.

### <a name="stop"/> AV.Asset#stop()
Pauses the decoding process of the asset.

### <a name="get"/> AV.Asset#get(event, callback)
Used for inspecting various parts of an audio file without actually decoding the entire file.  `event` is allowed to be either 'format', 'duration', or 'metadata'.  If the requested property has already been decoded at the time `get` is called, the callback is invoked immediately.  Otherwise, the asset waits until the requested event is emitted, at which point the callback is called and decoding is stopped.

### <a name="decodeToBuffer"/> AV.Asset#decodeToBuffer(callback)
Decodes the entire file and calls `callback` with a single `Float32Array` containing the decoded samples.  It is preferrable to use the streaming decoding APIs (e.g. data events), so use this as a last resort when using such a streaming API is impossible.

## Events

### <a name="buffer-event"/> 'buffer', percent
Emitted while the audio file is being loaded with a percentage between 0 and 100 representing the amount of the file that has been read so far.

### <a name="format-event"/> 'format', object
Emitted when the demuxer has decoded enough information to determine basic [format](Demuxer-Class-Reference#wiki-format) information about the audio file.

### <a name="duration-event"/> 'duration', msecs
Emitted when the duration of the audio file has been parsed.

### <a name="metadata-event"/> 'metadata', object
Emitted when any embedded metadata is decoded.

### <a name="decodeStart-event"/> 'decodeStart'
Emitted when decoding of the actual audio data begins.

### <a name="data-event"/> 'data', buffer
Emitted when audio data is decoded.  `buffer` is a [Float32Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays/Float32Array) containing decoded Linear PCM audio.  The data emitted by this event is always a `Float32Array`; if you need the original data as returned by the decoder, use the decoder's `data` event.

### <a name="error-event"/> 'error', err
Emitted when the an error is encountered in the decoding process.  Whenever an error is encountered, the decoding process is also stopped automatically.