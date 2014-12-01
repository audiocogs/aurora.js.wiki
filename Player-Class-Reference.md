The `AV.Player` class plays back audio data from various sources as decoded by the [AV.Asset](Asset-Class-Reference) class.  In addition, it handles common audio filters like panning and volume adjustment, and interfacing with an [AV.AudioDevice](AudioDevice-Class-Reference) to keep track of the playback time.

### Constructors
  * [new AV.Player](#constructor)
  * [fromURL](#fromURL)
  * [fromFile](#fromFile)
  * [fromBuffer](#fromBuffer)

### Properties
  * [buffered](#buffered)
  * [duration](#duration)
  * [playing](#playing)
  * [currentTime](#currentTime)
  * [volume](#volume)
  * [pan](#pan)
  * [format](#format)
  * [metadata](#metadata)
  * [asset](#asset)
  * [filters](#filters)

### Methods
  * [preload](#preload)
  * [play](#play)
  * [pause](#pause)
  * [togglePlayback](#togglePlayback)
  * [stop](#stop)

### Events
  * [buffer](#buffer-event)
  * [format](#format-event)
  * [duration](#duration-event)
  * [metadata](#metadata-event)
  * [ready](#ready-event)
  * [progress](#progress-event)
  * [error](#error-event)
  * [end](#end-event)

## Constructors

### <a name="constructor"/> new AV.Player(asset)
Creates a `AV.Player` with the specified [AV.Asset](Asset-Class-Reference).

### <a name="fromURL"/> AV.Player.fromURL(url)
Creates a `AV.Player` with an [AV.Asset](Asset-Class-Reference) pointing to the specified url.

### <a name="fromFile"/> AV.Player.fromFile(file)
Creates an `AV.Player` with a [AV.Asset](Asset-Class-Reference) pointing to the specified [File](https://developer.mozilla.org/en/DOM/File).

### <a name="fromBuffer"/> AV.Player.fromBuffer(buffer)
Creates an `AV.Player` with an `AV.BufferSource` pointing to the specified buffer.

`buffer` can be one of the following:

- an [AV.Buffer](Buffer-Class-Reference),
- an `ArrayBuffer`,
- a typed array,
- a Node `Buffer`, or
- even an [AV.BufferList](BufferList-Class-Reference) for decoding sequences of buffers.

## Properties

### <a name="buffered"/> AV.Player#buffered
The percentage of the audio file that has been buffered by the `source`.

### <a name="duration"/> AV.Player#duration
The duration of the audio file in milliseconds.

### <a name="playing"/> AV.Player#playing
Whether the file is currently playing.

### <a name="currentTime"/> AV.Player#currentTime
The current playback time in milliseconds.

### <a name="volume"/> AV.Player#volume
The volume of the player as a percentage from 0 to 100.  Change this property to adjust the output volume.

### <a name="pan"/> AV.Player#pan
The stereo pan of the player as a percentage from 0 to 100.

### <a name="format"/> AV.Player#format
The [format](Demuxer-Class-Reference#wiki-format) object describing the audio format as returned by the `demuxer`.

### <a name="metadata"/> AV.Player#metadata
An object containing any metadata embedded in the audio file.

### <a name="asset"/> AV.Player#asset
The backing [AV.Asset](Asset-Class-Reference) for the player.

### <a name="filters"/> AV.Player#filters
An array of [AV.Filter](Filter-Class-Reference)s that should be applied to the output audio.  Initially contains a `AV.VolumeFilter` and a `AV.PanFilter`.

## Methods

### <a name="preload"/> AV.Player#preload()
Starts loading the `asset` without playing it.

### <a name="play"/> AV.Player#play()
Starts playback for the `asset`.  If it hasn't been preloaded yet, [preload](#preload) will be called for you.

### <a name="pause"/> AV.Player#pause()
Pauses playback for the `asset` such that calling [play](#play) will start playback where it left off.

### <a name="togglePlayback"/> AV.Player#togglePlayback()
If the player is paused, start playback.  If the player is already playing, pause playback.

### <a name="stop"/> AV.Player#stop()
Stops playback of the `asset` in a destructive way.

## Events

### <a name="buffer-event"/> 'buffer', percent
Emitted while the audio file is being loaded with a percentage between 0 and 100 representing the amount of the file that has been read so far.

### <a name="format-event"/> 'format', object
Emitted when the demuxer has decoded enough information to determine basic [format](Demuxer-Class-Reference#wiki-format) information about the audio file.

### <a name="duration-event"/> 'duration', msecs
Emitted when the duration of the audio file has been parsed.

### <a name="metadata-event"/> 'metadata', object
Emitted when any embedded metadata is decoded.

### <a name="ready-event"/> 'ready'
Emitted when the audio file is ready to play.

### <a name="progress-event"/> 'progress, percent
Emitted while the audio file is playing with updates to the current playback time in milliseconds.

### <a name="error-event"/> 'error', err
Emitted when the an error is encountered in the decoding process.  Whenever an error is encountered, the decoding process is also stopped automatically.

### <a name="end-event"/> 'end'
Emitted when the audio file ends.