The `Player` class plays back audio data from various sources as decoded by the [Asset](Asset-Class-Reference) class.  In addition, it handles common audio filters like panning and volume adjustment, and interfacing with [AudioDevices](AudioDevice-Class-Reference) to keep track of the playback time.

### Constructors
  * [new Player](#constructor)
  * [fromURL](#fromURL)
  * [fromFile](#fromFile)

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

## Constructors

### <a name="constructor"/> new Player(asset)
Creates a `Player` with the specified [Asset](Asset-Class-Reference).

### <a name="fromURL"/> Player.fromURL(url)
Creates a `Player` with an [Asset](Asset-Class-Reference) pointing to the specified url.

### <a name="fromFile"/> Player.fromFile(file)
Creates an `Player` with a [Asset](Asset-Class-Reference) pointing to the specified [File](https://developer.mozilla.org/en/DOM/File).

## Properties

### <a name="buffered"/> Player#buffered
The percentage of the audio file that has been buffered by the `source`.

### <a name="duration"/> Player#duration
The duration of the audio file in milliseconds.

### <a name="playing"/> Player#playing
Whether the file is currently playing.

### <a name="currentTime"/> Player#currentTime
The current playback time in milliseconds.

### <a name="volume"/> Player#volume
The volume of the player as a percentage from 0 to 100.  Change this property to adjust the output volume.

### <a name="pan"/> Player#pan
The stereo pan of the player as a percentage from 0 to 100.

### <a name="format"/> Player#format
The [format](Demuxer-Class-Reference#wiki-format) object describing the audio format as returned by the `demuxer`.

### <a name="metadata"/> Player#metadata
An object containing any metadata embedded in the audio file.

### <a name="asset"/> Player#asset
The backing [Asset](Asset-Class-Reference) for the player.

### <a name="filters"/> Player#filters
An array of [Filter](Filter-Class-Reference)s that should be applied to the output audio.  Initially contains a `VolumeFilter` and a `PanFilter`.

## Methods

### <a name="preload"/> Player#preload()
Starts loading the `asset` without playing it.

### <a name="play"/> Player#play()
Starts playback for the `asset`.  If it hasn't been preloaded yet, [preload](#preload) will be called for you.

### <a name="pause"/> Player#pause()
Pauses playback for the `asset` such that calling [play](#play) will start playback where it left off.

### <a name="togglePlayback"/> Player#togglePlayback()
If the player is paused, start playback.  If the player is already playing, pause playback.

### <a name="stop"/> Player#stop()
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
Emitted while the audio file is playing with updates to the current playback time as a percentage from 0 to 100.

### <a name="error-event"/> 'error', err
Emitted when the an error is encountered in the decoding process.  Whenever an error is encountered, the decoding process is also stopped automatically.