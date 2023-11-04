# Audio output method from games supported by spice

### DirectSound (DSound)

DDR, popn, etc, including many older versions of games (IIDX24 and below).

Highest latency, but compatible with basically everything. Allows for multiple audio streams.

### WASAPI shared mode

Used by some games.

High latency, compatible with most devices. Allows for multiple streams.

You may need to set "Default Format" to the correct sample rate in Windows audio settings before starting the game.

### WASAPI exclusive mode

IIDX25-30 (LDJ), SDVX (nemsys), Gitadora, etc. Used by most newer games. Only allows one audio stream at a time (i.e., the game takes over all of audio)

Low latency, requires that audio device supports exclusive mode at the correct sample rate. Needs "Allow applications to take exclusive control" setting enabled in Windows audio settings, on by default.

### ASIO

Lowest latency. Requires special audio device to support ASIO, at specific format (e.g., https://iidx.org/infinitas_asio for IIDX, which needs Int24LSB)

So far, only IIDX TDJ and SDVX VM support ASIO. They both require a specific sound card, Asus Xonar AE. You can use options in Spice (-iidxasio and -sp2x-sdvxasio) to override this to use your own ASIO sound card. IIDX works reliably with some cards. No known cards for SDVX.

# Spice audio hooks

Spice has an audio hook that can accept **WASAPI exclusive mode** as input, and output as ASIO or waveOut. waveOut is not recommended. To be clear, MUST be set to WASAPI exclusive mode for this to work.

Use:

* `-audiohookdisable` to disable all of this; can be useful if you run into trouble, or to minimize latency.
* `-audiobackend asio` to convert WASAPI exclusive to ASIO.

