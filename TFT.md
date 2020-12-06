

The preenfm3 uses a cheap color TFT display in 2.8" (or 2.4") inches based on ILI9341 chip with a 240x320 pixels resolution.  

# Chose your TFT

This one works very well with the preenfm3. It can be found under different brand such as HiLetgo on amazon france.  

<img src="TFT/tft.jpg" /> 

I really wanted to use a widely available and cheap display. In addition this one has a built-in SD card reader which made a perfect candidate.  

These displays are actually a set of 3 (or 4) components :
* The TFT itself (that includes the ILI9341 chip).
* The red PCB with resistors, capacitors, and a 5v -> 3.3v adapter. There are several different ones available not all equals.
* The SD Card socket soldered on the PCB.
* Optionally the Touch glass on top of the TFT (in this case the PCB has an additional chip)

The touch layer is not used by the preenfm3, it decreases a bit the contrast, it adds a welcome protection, and it makes the TFT a bit thicker.  


Here are the components that are worth looking for.  

<img src="TFT/tft-components.jpg" /> 

* **U1** always here and is the 5v->3.3v convertor.
* **J1** leave open by default for the preenfm3. It powers the TFT with 5v and U1 is used.
* **Q1** transistor that makes use of VCC to power the TFT. 
* **U2** the touch screen chip. No touch screen : no chip.

**A note on Q1**  
The TFT leds are controlled by the LED pin.  
The STM32 has a GPIO connected to this pin to switch it on and off (and optionally adjust lightness).  
So it's better if your TFT PCB has a Transistor so that the GPIO does not feed directly the leds but only switch on/off the current that comes from VCC.


**Those TFTs have however some drawbacks**  
If you search the on the web, you'll see ILI9341 TFTs have a bad reputation.  
I think the reason is that it's very unstable and sensitive to all kind of electronic noise. When it crashes the screen stops responding and become white.  
So in firmware v0.99 i added some code that check every 0.5s the TFT status, and if it fails twice in a row, the TFT is reinitialized.  

On the preenfm3s i have, with latest firmware, the display is stable.


# TFT stability test

With firmware v0.99 you can test your TFT stability. 

<img src="TFT/tft-test.jpg" width="400px" /> 

First, on your SD card, backup your 2 default files : the mixer file that is loaded when you turn on your pfm3 (/pfm3/MIX.DFL) and the sequencer one (/pfm3/SEQ.DFL).  
Then copy those default [MIX](https://github.com/Ixox/preenfm3/wiki/TFT/MIX.DFL) and [SEQ](https://github.com/Ixox/preenfm3/wiki/TFT/SEQ.DFL) on your SD (backup yours first).  
Turn on your preenfm3 and check in **MENU > Config** that **TFT Reinit** is set to Auto.  
Then go in the SEQ and start playing the sequence.  
All level meters start moving. Turn off the sound, it's a TFT benchmark not a sound test ;)  
Monitor the '0' counter in the top left corner. It counts the number of time the preenfm3 needed to reinit your TFT.  
Keep it running 30 minutes or 1 hour. And check this number at this end.
If it's 0, you're good.  
If it's 1, you're also good, the TFT re-initialization does not interrupt the audio and midi threads. The consequence is the TFT being white during 1 second.  
Report on the forum if you think you have something wrong in this [thread](https://ixox.fr/forum/index.php?topic=69737.0).
