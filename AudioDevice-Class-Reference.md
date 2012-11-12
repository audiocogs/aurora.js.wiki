The `AV.AudioDevice` class is responsible for interfacing with various audio APIs in browsers, keeping track of the current playback time based on the device hardware time, and the play/pause/seek state.  It emits the `refill` event with a buffer to fill with audio data when it needs new audio data.

### Constructor
  * [new AV.AudioDevice](#constructor)

### Properties
  * [playing](#playing)
  * [currentTime](#currentTime)

### Methods
  * [start](#start)
  * [stop](#stop)
  * [seek](#seek)

### Events
  * [refill](#refill)
  * [timeUpdate](#timeUpdate)

## Constructor

### <a name="constructor"/> new AV.AudioDevice(sampleRate, channels)
Creates a new `AV.AudioDevice` with the specified sample rate and number of channels.

## Properties

### <a name="playing"/> AV.AudioDevice#playing
Whether or not the device is currently playing.  Changing this property will not have any effect.  Think of it as read-only. :)

### <a name="currentTime"/> AV.AudioDevice#currentTime
The current playback time in milliseconds.

## Methods

### <a name="start"/> AV.AudioDevice#start()
Creates the correct audio device for the current browser if it hasn't already been created, and starts emitting [refill](#refill) and [timeUpdate](#timeUpdate) events and updating the `currentTime`.

### <a name="stop"/> AV.AudioDevice#stop()
Stops emitting all events and updating `currentTime`.

### <a name="seek"/> AV.AudioDevice#seek(time)
Seeks the `currentTime` to the given time.

## Events

### <a name="refill"/> 'refill', buffer
Emitted whenever the device needs new audio data to play back.  Emitted with a [Typed Array](https://developer.mozilla.org/en/JavaScript_typed_arrays) to fill with Linear PCM audio data.

### <a name="timeUpdate"/> 'timeUpdate', msecs
Emitted every 200 milliseconds while the device is playing with an update to the current playback time, based on the actual device time.

***

# Device Interface

The `Device` interface describes the methods and properties you must implement if you want to provide support for additional audio APIs.

### Constructor
  * [new Device](#device)

### Properties
  * [supported](#supported)

### Methods
  * [destroy](#destroy)
  * [getDeviceTime](#getDeviceTime)

### Registering and Creating
  * [register](#register)
  * [create](#create)

## Constructor

### <a name="device"/> new Device(sampleRate, channels)
Creates a new instance of the device with the specified sample rate and number of channels.  The device must start emitting [refill](#refill) events as soon as it is created.

## Properties

### <a name="supported"/> Device.supported
Whether or not the device is supported on the current browser or platform.

## Methods

### <a name="destroy"/> Device#destroy()
Destroys the device and stops emitting [refill](#refill) events.

### <a name="getDeviceTime"/> Device#getDeviceTime()
Returns the current device time.

***

# Registering and Creating Devices

### <a name="register"/> AV.AudioDevice.register(device)
Once you've implemented the `Device` interface, you must register it with the `AudioDevice` class using this method.

### <a name="create"/> AV.AudioDevice.create(sampleRate, channels)
Finds the first supported audio device and returns an instance with the specified sample rate and number of channels.