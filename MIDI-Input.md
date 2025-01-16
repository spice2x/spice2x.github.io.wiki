> [!NOTE]  
> Please update to the latest beta to get MIDI support updates.

## MIDI concepts

### MIDI channels
MIDI is transmitted over a single channel. There are channels 1 through 16.

When you plug in a MIDI instrument to your PC (through an adapter or over USB), typically, it will use **Channel 1**. For drum kits, it's very common for them to use **Channel 10**. However, it can vary; check the manual of your MIDI equipment.

### Notes, CC, and Pitch Bend
There are three types of controls that can be used as input:

#### Notes
Notes 0-127 correspond to a musical note.

Spice will also display the equivalent note names as well - Note #0 is C-1, note #1 is C#-1, note #53 is F3, and so on.

Things like piano keys and drum pads would typically have a corresponding note number. If you are unsure, consult the manual of your instrument.

Each note has an on/off state (digital button state) and associated note velocity. Velocity will vary but only if your instrument is velocity-sensitive.

#### CC

CC stands for Continuous Control. These are knobs, pedals, toggle buttons, sliders, etc.

* CC #0-31 are double precision controls (e.g., hi-hat pedals using piezo is typically CC#4) 
* CC #64-69 On/Off controls (e.g., sustain pedals are typically #64)
* CC #70-95, 102-119 are single precision controls (depth controls - pretty rare except in high end MIDI equipment)

#### Pitch Bend

Pitch bend controllers are also supported. These can be seen on some MIDI keyboards. These are analog controllers.

## MIDI in `Buttons` tab

Notes, CC, and pitch bend can be mapped as a button.

To bind a button,

1. Open `Buttons` tab
1. Click on `Bind` button (and **not** the `Naive` button!)
1. Press / tap / adjust the desired MIDI control

Hopefully, the control was bound automatically using the automatic "learning" detection above. If that wasn't successful:

1. Click on `Edit` button
1. Change `Device Identifier` to your MIDI instrument
1. Pick one of `Midi Note`, `MIDI Continuous Control (CC)`, or `Pitch Bend`
1. IMPORTANT: double and triple check which `MIDI Channel` is being used.
1. Manually adjust the note# or cc# to match what you expect. If you are unsure which number, consult the manual of your instrument.

## MIDI in `Analogs` tab

CC and pitch bend up/down are supported for analog binding.

1. Open `Analogs` tab.
1. Click `Bind`.
1. IMPORTANT: use the desired control; e.g., twist knobs, press hard on pedals, use the pitch bend dial, etc, *right now*.
1. Expand the `Device` drop down and select your MIDI device.
1. Expand the `Control` drop down and pick your CC / pitch bend control.
1. Except in very rare circumstances, you should leave `Deadzone` in 0.
1. Check `Invert Axis` as needed.