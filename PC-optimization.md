To reduce desyncs, frame drops, and stuttering:

* For NVIDIA GPU, use Add NVIDIA application profile (-sp2x-nvprofile) option. 
* Always turn off VRR features - G-SYNC, FreeSync, Adaptive Sync should be always OFF.
* Set GPU to "maximum performance" and Windows power profile to High Performance.
* If you're on a laptop, make sure it's plugged into a power source. If it has switchable graphics (iGPU + dGPU), make sure it's set to use the dGPU for spice.
* Use Process Affinity (-sp2x-processaffinity) to avoid using the lower-numbered processors. Avoiding the first physical core is especially helpful since it tends to be busy with various affinitized work and drivers.
* If log.txt tends to be spammed with messages, it can affect performance; set Log Level (-loglevel) to Fatal if this becomes an issue. Remember to set it back to the default if you want to share log.txt with others for troubleshooting.
* Process Priority (-sp2x-processpriority) can help but it's recommended that you just leave it to the default.
* Don't leave spicecfg.exe open, due to the way the ImGUI framework is designed, it sues a lot of CPU cycles painting the UI.
* Follow https://iidx.org/infinitas_pc - do it for spice(64).exe instead of bm2dx.exe, of course