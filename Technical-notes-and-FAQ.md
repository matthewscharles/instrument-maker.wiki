# Technical notes

At present, I anticipate that in order to use this framework effectively, you'll need to download an SD card image for a Bela or Raspberry Pi (available soon). This is in part due to reliance on external libraries, which would need better documentation to install from scratch. Furthermore, on the Raspberry Pi, we'll need to set up instructions to boot directly to the software.

For the time being, the "source code" is available here.  If you want a disk image to test, just let me know.  Version control is kind of limited due to the nature of Pd files, but I'm trying to break it down enough that we can observe changes in units/abstractions.

## Interaction with sensors

Pure Data running on Bela is a thing of beauty: sensor inputs are treated as audio information.  Analog inputs are accessed through the `[im.input]` abstraction (with an argument matching the analog input), and connected directly to a virtual instrument.

At present, the most flexible way to recreate this experience with a Raspberry Pi (also a thing of beauty, in its own way, and a bit cheaper) appears to be through an affordable Arduino board running [Firmata](https://www.arduino.cc/en/reference/firmata). In practical terms, this requires dropping in an `[im.firmata]` object, which tells the `[im.input]`objects to look at Arduino inputs rather than the Bela's audio ADC.

I have code hidden away somewhere that works with the [Bare Conductive Pi Cap](https://www.bareconductive.com/shop/pi-cap/), and the Touch Board is a great way to get MIDI in quickly and easily.

Otherwise, the [kviky](https://www.kickstarter.com/projects/18932239/quickstarter-kviky-easy-audio-prototyping-for-rasp?ref=ksr_email_backer_survey_confirmation) also looks like an interesting solution. Hoping to test this when I receive mine next month.

### What about sensors that communicate over I2C, the HSR-04 etc?

I don't understand how to do this natively with Bela yet, but maybe that's something to work out down the line.  Going through an Arduino would be fine. Unsure about Firmata here, my preference is usually to work with an ATmega32U4-based board and send MIDI over USB, which we can guarantee to pick up in Pd Vanilla.

### Can it process audio input and sample?

Yes, but not yet in the examples I have uploaded so far.

### Interaction with actuators?

No reason not to, and my initial attempts included a lot of this! But focussing on audio output keeps it simple, sort of, for now.  

### MIDI output/what if I just want to make a controller?

As above..but there are lots of great things that do this already, and this was the focus of the accompanying AMT Arduino library.

### What about output to my modular or similar CV/gate synth?

[Ok, I'll make an exception](https://twitter.com/matthewscharles/status/1096605603579990016) ;) since this is all running at audio rate, this can integrate quite nicely. People do this with Pure Data (and Bela) already.