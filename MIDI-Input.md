> [!NOTE]  
> Please update to the latest beta to get MIDI support updates.

## MIDI concepts

### MIDI channels
MIDI is transmitted over a single channel. There are channels 1 through 16.

When you plug in a MIDI instrument to your PC (through an adapter or over USB), typically, it will use **Channel 1**. For drum kits, it's very common for them to use **Channel 10**.

## MIDI Notes


## MIDI in `Analog` tab

CC and pitch bend up/down are supported for analog binding.

1. Open `Analogs` tab.
1. Click `Bind`.
1. IMPORTANT: use the desired control; e.g., twist knobs, press hard on pedals, use the pitch bend dial, etc, *right now*.
1. Expand the `Device` drop down and select your MIDI device.
1. Expand the `Control` drop down and pick your CC / pitch bend control.
1. Except in very rare circumstances, you should leave `Deadzone` in 0.
1. Check `Invert Axis` as needed.