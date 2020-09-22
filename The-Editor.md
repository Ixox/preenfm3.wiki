
The editor is the place where you can modify all the parameters that defines the sound.  
This part has some sub-menus.   
I know lots of people hate sub-menus but i think thee navigation here is quite easy and fast thanks to the self-explanatory graphical user interface.
There is only 1 level submenu.  
Buttons name indicate the menu you'll go into, and you always come back by pressing the **Edit** button or the **Menu** button.


The Editor home page looks like this :

![The Editor](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0001.png)

In all editor pages, you can see a waveform of the sound that is currently played by the instrument you're editing.
You can also always see the FM algo, which is very useful when editing the operator or the modulation indices.  

The 6 submenus we'll see in details bellow are:

* **FM** : Algo, modulation indices, and mix/pan of the carrier operators
* **Oper** : operators oscillator and envelope
* **Matrix** : source, multiplier and destinations of the 12 rows
* **Modul** : 3 Lfos, 2 envs, 2 steps and some midi based note modulator.
* **Arp/Fx** : arpeggiator and effects/filters
* **Perf** : Performance parameter


# FM

### FM > Engine

![The Editor](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0002.png)

**Algo** : Choosing the algorithm defines how the operators are chained. which operators are carriers, which are modulators.  
**Voice** : Mono or Poly. Mono allows to define the portamento. It only makes sens if it fits the number of voices define in the mixer. Mono = 1 voice, Poly > 1. The param is displayed in red if there is a problem.  
**Porta** : If mono(1) is defined above, this parameter specify the speed at which the sound will glide from a note to an other if notes are overlapping.  
**Velo** : How much the note velocity impact the sound volume. 0: none, 16: full. Even when 0 is set, the velocity can modify other target in the modulation matrix.  

### FM > MI

Here you can define the modulation index (MI)

![The Editor](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0003.png)

Press a second time on the button to modify how velocity adds to the MI.  
The label of the parameter has the pattern **A-B**. A is the source and B the destination of the MI. **2-1** will modify the MI that comes from operator 2 to operator 1. If you turn the associated encoder, you'll see the line from 2 to 1 turning yellow.

### FM > Mix

Here you can adjust the volume and the pan of each carrier operators.  
Mix3/Pan3, for example will modify the volume and pan of operator 3.

# Oper

A FM algo uses between 3 to 6 operators.  
These operators have lots of parameters that can be modified here.
Those parameters are the waveform of the oscillator, how its frequency is affected by the midi note it receives, and a 8 points loop-able envelope.  

![The Editor](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0008.png)

The waveform is visible when the OSC view is selected event for user loaded waveform.  
The envelope is visible when the ADS or R view is selected. The top right number in the envelope is the number of seconds of the envelope at this point. It can increase or decrease to optimize the envelope view.  

On the bottom row you can see 2 buttons : << and >>. Use them to chose the operator you want to edit.  
The current edited one is written in blue at the top and has a yellow square around it in the algo diagram.  

# Matrix

![The modulation matrix](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0010.png)

Each button gives access to 2 of the 12 rows.  
Encoders allow to modify sources, multiplier and the 2 destinations.  

The matrix sources can be chosen from midi parameters (velocity, modwheel...) or from the low frequency modulator defined in the next chapter.

# Modul

In the list of modulators you can use as modulation matrix sources you'll find : 3 LFOs, 2 envelopes, 2 step sequencer, some midi note modifiers.

### Modul > Lfos

![LFOs](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0011.png)

The LFOs is always displayed (as a background to the real time oscilloscope) in this page.  
So you can see immediately how the shape, frequency, ramp, bias and phase affect the waveform.  

### Modul > Envs

![Free envelope](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0013.png)

You have 2 different free envelope to use in the matrix source.  
The first one is a regular ADSR envelope.  
The second one is loop-able envelope with the 3 following phases: silence, attack, decay. The loop specify where to loop when the end is reached.  

The shape of the envelope is always drawn as well as the scale (in seconds) in the top right of the oscillator.  


### Modul > Steps

![Step sequencers](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0014.png)


### Modul > Midi

![Midi modifiers](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0015.png)


# Arp/Fx

![Midi modifiers](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0016.png) | ![Midi modifiers](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0019.png)

# Perf

![Midi modifiers](https://github.com/Ixox/preenfm3/wiki/images/ed/IMG_0018.png)



# Perf




