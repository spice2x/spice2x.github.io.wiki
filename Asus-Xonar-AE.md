## Introduction
Asus Xonar AE is an audio card used by some configurations of Bemani PC. Namely:

* IIDX Lightning Model (Heroic Verse and up)
* IIDX old cab (only the ones that upgraded the PCB upgrade for "J:E:A" kit during IIDX Resident. Resident and up)
* SDVX Valkyrie Model cabinets

It is also used in Konami's consumer gaming PC line, ARESPEAR, marketed for use with Infinitas.

The main purpose of this sound card is to use its ASIO capabilities.

## Compatibility

As described [here](https://github.com/spice2x/spice2x.github.io/wiki/Audio-modes-demystified), it will work great with games that officially use this card, which is just IIDX and SDVX.

It also seems to work well with PC rhythm games with ASIO support, such as Infinitas, DJMAX, and EZ2ON.

While the card works great for ASIO, it's actually **not** good for other games that use WASAPI - shared or exclusive. For example, Gitadora will result in completely garbled or distorted audio.

You will also not be able to directly capture audio when ASIO is in use. You are able to adjust Windows audio volume, however.

## Setting up hardware

The card has the following ports in order:

`Mic/LineIn, Headphone, Front, Rear, Center, Side, SPDIF Out(Optical)`

The jack configuration depends on the game. For most scenarios, plugging speakers or headphones into Front jacks will work. For game-specific jackread the bottom of this page.

Note that SPDIF (optical out) won't work for our scenario.

## Setting up software

1. Get Asus Xonar AE. There are many models in the Xonar line, but do note that they can be very different - depending on the model, they will use completely different chips.
1. Install the [official driver](https://www.asus.com/us/motherboards-components/sound-cards/gaming/xonar-ae/helpdesk_download?model2Name=Xonar-AE) from Asus. 
1. Open the Sonic Studio app that was installed. You can enable or disable audio effects, or switch between Speakers and Headphones mode. For IIDX/SDVX, it must be in Speakers mode, not Headphones.
1. To adjust ASIO buffer size, right click on Sonic Studio tray icon and click on `Open ASIO` settings. It's usually fine to leave it at 4ms.
1. In Spice: 
    * For IIDX, Spice will automatically detect the audio card and use ASIO. Leave `-iidxasio` as blank, and `-iidxsounddevice` as the default or asio, NOT wasapi. Both LDJ And TDJ will work.
    * For SDVX, leave `-sp2x-sdvxasio` as blank. The game will try to use ASIO first, and if that fails, fall back to WASAPI. Both KFC (Nemsys) and UFC (VM) modes will work.
    * If anything goes wrong, check the log.

### Getting headphones to be natively recognized by IIDX and SDVX

As mentioned above, keep Sonic Studio in speakers mode and not headphones mode, and plug in your headphones into Rear jack.

