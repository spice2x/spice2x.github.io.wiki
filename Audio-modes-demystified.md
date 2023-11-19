# Audio output method from games supported by spice

### DirectSound (DSound)

DDR, popn, etc, including many older versions of games (IIDX24 and below).

Highest latency, but compatible with basically everything. Allows for multiple audio streams. Audio can be captured.

### WASAPI shared mode

Used by some games.

High latency, compatible with most devices. Allows for multiple streams. Audio can be captured.

You may need to set "Default Format" to the correct sample rate in Windows audio settings before starting the game.

### WASAPI exclusive mode

IIDX25-30 (LDJ), SDVX (nemsys), Gitadora, etc. Used by most newer games. Only allows one audio stream at a time (i.e., the game takes over all of audio)

Some games using WASAPI exclusive mode can be patched (DLL hex edit) to use shared mode instead.

Low latency, requires that audio device supports exclusive mode at the correct sample rate. Needs "Allow applications to take exclusive control" setting enabled in Windows audio settings, on by default.

Audio cannot be captured, so a workaround is needed to record or share the audio stream.

### ASIO

Lowest latency. Requires special audio device to support ASIO, at specific format (e.g., https://iidx.org/infinitas_asio for IIDX, which needs Int24LSB), as the game directly communicates with the audio card, skipping Windows audio layers.

Audio cannot be captured, so a workaround is needed to record or share the audio stream.

So far, only IIDX and SDVX support ASIO. The games look for a specific sound card, Asus Xonar AE. If you purchase this card and install it, it will just work. Alternatively, you can use options in Spice (`-iidxasio` and `-sp2x-sdvxasio`) to override this to use your own ASIO device. IIDX works reliably with some cards and software ASIO devices. SDVX is more picky, but it does work with FlexASIO.

IIDX requires `Int24LSB` output format at 44.1kHz. You can use [this application](https://web.archive.org/web/20190615192644/http://otachan.com/ASIO%20caps_009.1.7z) to check what your sound card supports.

# Spice audio hook

Spice has an audio hook that can accept **WASAPI exclusive mode** as input, and output as ASIO. To be clear, MUST be set to WASAPI exclusive mode for this to work. Otherwise, spice hooks will not hook.

Use:

* `-audiohookdisable` to disable all spice audio hooks; can be useful if you run into trouble, or to minimize latency.
* `-audiobackend asio` to convert WASAPI exclusive to ASIO. waveOut is possible but not recommended or well tested.
* `-asiodriverid` to change your ASIO output device used by the audio hook. This requires an index (number). If you don't know what number to use, open up log.txt to see the list of ASIO devices on your PC.

Whenever possible, you should use the native audio output from the game, instead of going through the Spice audio hook, as conversions via the audio hook will add to latency.

This is especially true if you are using software ASIO drivers (ASIO4ALL or FlexASIO). Effectively, you are converting WASAPI Exclusive, to ASIO, then again back to WASAPI (shared or exclusive) then finally to your audio device. This results in noticeably higher latency compared to just setting up the game to output shared mode directly to your audio device. Therefore, unless you have an incompatibility issue, it is **not** recommended that you use software ASIO drivers.

# Other audio hooks and hacks

[hypersonik](https://github.com/decafcode/hypersonik) for hooking older IIDX versions (IIDX24 and below) to use WASAPI instead of DSound.

[REAL](https://github.com/miniant-git/REAL)to minimize DSound and shared mode WASAPI latency - works well for popn.

[win-capture-audio](https://github.com/bozbez/win-capture-audio) OBS plugin for capturing audio from specific application



