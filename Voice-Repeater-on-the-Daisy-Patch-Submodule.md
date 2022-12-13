Project by _Simon Nakane Marcil_.

The Voice Repeater project is a simple program detecting voice (sound) from an audio input to the Daisy Patch Submodule and playing back the detected sound to the user. This is a final Project for the course Fall 2022 MUMT 306 Music and Audio Computing 1 at McGill University.

# Objective
A toy inspired this project.

![toy](https://cdn.fcglcdn.com/brainbees/images/products/438x531/10522568a.webp)

The motivation of this project is to learn how to use a microcontroller in audio context other than the Arduino seen in class. 
Conveniently, I had the [Daisy Patch Submodule](https://www.electro-smith.com/daisy/patch-sm) from Electrosmith for a different project.
With the need to learn the functionality of this board, replicating this voice repeating toy is a simple project to do exactly that.
I would be using material learnt in class such as C++ programing and electronic circuits to complete this project.

# Research
Research for this project focuses on figuring out particularities about our target board and how sound detection can be conducted.

## Daisy Patch Submodule
The Electrosmith Daisy Patch Submodule is a lightweight microcontroller for modular synthesis application. Featuring a STM32H750 processor and other additional computational resources, it is a powerful board for typical application.
One board particularity comes from Eurorack format modules. Constructed for this format, the board needs a +/-12 V power supply to function properly. This voltage is used to power the on board operational amplifiers for modular synth control voltage inputs and outputs.
Additionally, Electrosmith provides a C++ hardware abstraction library called libDaisy. Within libDaisy the audio abstraction is implemented with an audio callback.

Audio callback is a new concept not covered in class. To explain, audio callback can be interpreted as a function that is called when the hardware has a block of audio ready to be processed. This audio block is memory buffer that is filled with audio samples from an input.
There are three parameters affecting the behavior of this callback. First, the block size which determines how many samples it fill the audio buffer with. Second, the sample rate indicates the sampling frequency or how fast it samples the input audio. Lastly, bit depth specifies how precisely the audio samples are quantized. With these parameter one controls how much information each audio block contains.

## Sound detection
To detect sound, input signal energy is measured. The a simple formula for energy is the square sum of each sample.
> E = Sum(x(n)^2)

When implementing this with audio callback, each audio block is treated as a snippet of our input signal. Therefore, calculate energy for each block and a measure over time is obtained. Compare this measurement to a value and determine whether there is sound in the input or not.
However, by nature sound varies a lot and is noisy. To make detection more reliable, a digital filter can be implemented. The leaky integrator is a simple filter to implement which smooth out changes in a signal. Applying it to the energy measurements, changes in its running value will gradually change due to dependence on the previous value.
> y[n] = (1-a) * E[n] + a * y[n-1]

# Design
![voice repeater](https://github.com/SimonNM/MUMT306-VoiceRepeater/blob/8e8f4875104211873f333e947bb37bcff9d1bfe9/wiki%20imgs/voice%20repeater.jpg)
## Hardware
The figure below is a circuit diagram showing the connection between each component and the Daisy Patch Submodule. A part from the board, the device uses two stereo 3.5 mm jacks, a button, a potentiometer, and a dedicated Eurorack power supply.
* The audio jacks are the input and the output. From its connection, the input is actually mono and can have any audio source such as a microphone connected to it. The output is stereo and would have a speaker connected to the device.
* The button is used to play back its current recording.
* The potentiometer is volume adjustment for the output.

![circuit diagram](https://github.com/SimonNM/MUMT306-VoiceRepeater/blob/main/wiki%20imgs/voice%20repeater%20circuit.jpg)

## Software
![State diagram](https://github.com/SimonNM/MUMT306-VoiceRepeater/blob/main/wiki%20imgs/recorder%20state%20diagram.jpeg)
![Flow chart](https://github.com/SimonNM/MUMT306-VoiceRepeater/blob/main/wiki%20imgs/recorder%20flow%20chart.jpeg)

# Results


# Further Improvements
