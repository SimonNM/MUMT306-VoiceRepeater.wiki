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
For the project, the Recorder class was created. It was inspired from the Looper class provided in the Daisy DSP library called daisysp.
Behaving similar to a voice recorder, the figure below shows its state diagram. There are four possible states (empty, idle, recording, and playing) that the recorder can be in. Then there are the class functions to switch between these states.
* Empty is the initial state of the recorder and is an idle state when there is no recording to playback.
* Idle is the state where the recorder is ready to record new audio or playback the current recording.
* Recording is the recorder state when it is recording audio input.
* Playing is the state when playing back a recording.

![State diagram](https://github.com/SimonNM/MUMT306-VoiceRepeater/blob/main/wiki%20imgs/recorder%20state%20diagram.jpeg)

Key behaviors where implemented when switching between states to behave like the original toy that inspired this project. The first behavior is playing back the recording right after its completion. This is the toy's charming and annoying feature that repeats your voice. Not only does trigRecord() start a recording, but also ends a recording and changes state to playing immediately. A second important behavior is how a recording can not start while playing back audio. This is an important safety feature to avoid feedback loop where the toy keeps on repeating because it hears itself through the speaker.

When initializing the recorder, it requires a buffer to record the audio into. In this program, the buffer records a maximum of one minute but can be varied given that the hardware has enough memory resource (RAM). The most important function interfacing with this buffer is the process() function. This function called for each audio sample writes the passed sample into the buffer in recoding mode. In playing mode, instead it returns a sample in the buffer in iterating order and will automatically change state at the end of the recording.

The following flow chart breaks down the steps in the audio callback implementing sound detection. The key design here is to trigger the recording if sound is detected in the input and stop the recording when there's no more sound. First of all, there is an energy threshold determining whether the input block is considered to have sound or not. Since audio blocks are really short snippets of sound, a count of how many n blocks had sound is kept. For instance, this count is used to ensure that there was sound in the past 0.5 second of the input. With certainty of sound in the past 0.5 second, a recording can be triggered to start. Keeping a running count also serves as a indication when there's no more sound. The recording can be stopped when the count reaches zero. Note that there is a separate buffer keeping n past audio blocks for it to start recording at the beginning of the sound that it used to detect sound.

![Flow chart](https://github.com/SimonNM/MUMT306-VoiceRepeater/blob/main/wiki%20imgs/recorder%20flow%20chart.jpeg)

# Results
Calibrated for a microphone in a computer, the device worked exactly like the toy. The audio input is a four channel microphone array with 16 bit depth and 48 kHz sampling rate. Without any computer processing, the raw microphone audio is outputted from the computer with again 16 bit depth at 48 kHz.
The device itself is programmed with an audio callback to handle **256 block size** with a **sampling rate of 48 kHz**. Adjusting in code sensitivity parameters, it detects sound if **50% of 0.53 second** is **above the threshold of 1**. Furthermore, the leaky integration uses a **smoothing coefficient of 0.9**. In conclude, results obtained from these adjustment are satisfactory and achieves voice detection through the utilization of the Daisy Patch Submodule.

# Further Progression
If the project were to continue and expanded further, voice detection with out a threshold would be interesting. This idea would detect specifically change in noise level. This way calibration for a specific microphone or input would be unnecessary. A running average of the energy would be kept representing the ambient noise. The sensitivity would depend on how big of a difference is needed from this average to detect it as a sound.