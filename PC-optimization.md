To reduce desyncs, frame drops, and stuttering:

## General advice
* Follow https://iidx.org/infinitas_pc - do it for spice(64).exe instead of bm2dx.exe, of course.

## CPU
* Set Windows power profile to High Performance to keep the processor frequencies high.
* Use Process Affinity (`-sp2x-processaffinity`) to avoid using the lower-numbered processors. Avoiding the first physical core is especially helpful since it tends to be busy with various affinitized work and drivers.
* Process Priority (`-sp2x-processpriority`) can help but it's recommended that you just leave it to the default.
* If you're on a laptop, make sure it's plugged into a power source. 
* If `log.txt` tends to be spammed with messages, it can affect performance; set Log Level (`-loglevel`) to Fatal if this becomes an issue. Remember to set it back to the default if you want to share `log.txt` with others for troubleshooting.

## GPU

* For NVIDIA GPU, use Add NVIDIA application profile (`-sp2x-nvprofile`) option. 
* Always turn off VRR features - G-SYNC, FreeSync, Adaptive Sync should be always OFF.
* Set GPU to `maximum performance` 
* If your laptop has switchable graphics (iGPU + dGPU), make sure it's set to use the dGPU for spice.
* Play at the right refresh rate; 60Hz for most games, and 120Hz for IIDX/SDVX when enabled. Sure, you can boot the game with various hacks at different refresh rate (like 165Hz) but there is no guarantee that the game will behave correctly.

## Audio
* Prefer to use exclusive WASAPI or ASIO, and avoid shared mode WASAPI whenever possible. See [this page](https://github.com/spice2x/spice2x.github.io/wiki/Audio-modes-demystified) for more details.
