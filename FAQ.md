
**Is preenfm2 still supported ?**

Yes.  
I’ll continue fixing bugs when they’re found and add new features when they’re not to hard to implement, such as the recent second target per row in the modulation matrix.  
As of september 2020, if you're after a stable and well finished product, you should with the preenfm2.
The R6 PCB associated to a cheap LCD display can make a very affordable power full FM synth.

**Is the preenfm3 fiwmare open source ?**

yes.

**Is the preenfm3 open hardware ?**

The main PCB is not. I need to sell PCBs to cover the expenses of all the  prototypes i ordered for the preenfm3.
The control board is open hardware. So you can customize it adding new buttons, leds, encoders, pot etcc.
I’ll also provide my version of the enclosure for 3D printing.

**What are the differences with the preenfm2 ?**

* More powerfull MCU with more memory which allowed me to :
  * increase the number of voices to 16 with 6 operators FM
  * sample frequency is 48Khz vs 42Khz for the preenfm2.
  * The selected effect is now applied per voice and not for the full instrument
  * 6 independant instruments

* 240×320 pixels color TFT display for better UI and an oscilloscope.

* Midi filter and note shift per instrument.

* Scala scale per instrument.

* 3 dual channel 24 bits DAC to offer 6 independant audio output.

* Mixer section

* Sequencer section : realtime and step sequencer


**Why isn't ```<Add your feature here>``` supported ?**

Let's discuss that [on the forum](http://ixox.fr/forum/index.php?board=8.0).  
But before, keep in mind that : 
* i develop the preenfm3 during my free time
* the firmware is open source so everybody can contribute to it ;)

