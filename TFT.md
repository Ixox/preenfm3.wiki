

The preenfm3 uses a cheap color TFT display in 2.8" (or 2.4") inches based on ILI9341 chip with a 240x320 pixels resolution.  

# Chose your TFT

<img src="TFT/tft.jpg" > 

I really wanted to use a widely available cheap display and in addition this one has a buil-in SD card reader which made a perfect candidate.  

So what you can find on ebay/amazon is a set of 3 (or 4) components :
* The TFT itself (that includes the ILI9341 chip)
* The red PCB with resistors, capacitors, and a 5v -> 3.3v adaptor.
* The SD Card socket
* Optionaly the Touch glass on top of the TFT (in this case the PCB has an aditional chip visible as U2 on the above picture)

The touch layer is not used by the preenfm3, it decreases a bit the contrast, it adds a nice protection, and it makes the TFT a bit thicker.

The TFT leds are powered by the LED pin.  
The STM32 has a GPIO connected to this pins to switch it on and off (and optionally adjust lightness). So it's better if your TFT has a Transistor so that the GPIO does not feed directly the LED but only switch on/off the current that comes from VCC.
For that the PCB must have two 3-pins components (U1 and Q1 on the picture).  
* U1 is always here and is the 5v->3.3v convertor.  
* Q1 is the transistor, and is better to use in the preenfm3.

Those TFTs have however some drawbacks.  
If you search the on the web, you'll see ILI9341 has bad reputation.  
I think the reason is that it's very unstable and sensitive to all kind of electornic noise. When it crashes the screen stops responding and become white.  
So in firmware v0.99 i added some code that check every 0.5s the TFT status, and if it fails twice in a row, the TFT is reinitialized.  

# TFT stability test

With firmware v0.99 you can test your TFT stability. 

<img src="TFT/tft-test.jpg" width=400> 

First, copy those default [MIX](https://github.com/Ixox/preenfm3/wiki/TFT/MIX.DFL) and [SEQ](https://github.com/Ixox/preenfm3/wiki/TFT/SEQ.DFL) on your SD (backup yours first).  
Turn on your preenfm3 and check in **MENU > Config** that **TFT Reinit** is set to Auto.  
Then go in the SEQ and start playing the sequence. All level metters starts moving. Turn off the sound, it's a TFT benchmark, the audio is awfull ;)  
Monitor the '0' counter in the top left corner. It counts the number of time the preenfm3 needed to reinit your TFT.  
Keep it running 30 minutes or 1 hour. And check this number at this end.
If it's 0, you're good.  
If it's 1, you're also good, the TFT reinitialization does not interupt the audio and midi threads. The consequence is the TFT being white during 1 second.  
Report on the forum if you think you have something wrong in this [thread](https://ixox.fr/forum/index.php?topic=69737.0).
