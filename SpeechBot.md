# SpeechBot Members
[Shannon Bisges](https://github.com/sebisges)

[Josh Collins](https://github.com/joshcollins1008)

[Derrick Harms](https://github.com/dharms)

[Jamie Robinson](https://github.com/fjrobinson)

[Colby Soden](https://github.com/ColbySoden)

[Alec White](https://github.com/acwhite211)

# Summary
The overall goal of this project is to generate speech vowel sounds based off of EMG input from vocal tract muscle movements. The project is separated into two parts for development purposes: the speech synthesizer and EMG Decoder. 

An extensive description is located on our team wiki, the link is located below.

# Lab Time
Wednesday 1pm - 3pm

# Spring Semester Midterm Update
## Synthesizer
* GUI: In the process of determining the most useful UI for research. Using Haskell blank canvas library to display vocal and nasal tract areas per 5ms.
* PI: Compiling and running current Synthesizer code.
* Dynamic Optimizations: Currently running synthesizer from articulation data to sound in real time. Set up for Python wrapper, waiting on EMG Machine Learning and Decoder.

## EMG
* Obtained usable data for Machine Learning.
* Created Machine Learning Algorithm to predict sounds. Reworking to produce muscle parameters instead.
* Decoder: The signals from sensors produce noise, working to filter out the frequencies from specific muscles.

Once Decoder is producing specific frequencies.

1. Create a bandwidth filter
1. Run Hilbert Transformation to find the quadratic mean variable on signals
1. Run a low pass filter and discard noise above an upper bound frequency

# Spring Semester Midterm Goal
## Synthesizer
* Working GUI
* Optimized Raspberry Pi (get it working or rule that it's not feasible)
* Dynamic Optimizations - Ready to run from EMG to Synthesizer Dynamically and Quickly - Create a Python Wrapper for the C++ code

## EMG
* Get usable data in order to complete the Machine Learning Algorithm
* Create Machine Learning Algorithm
* EMG Sensors not feasible (too expensive)
* Ready to connect the Machine Learning Algorithm to the Synthesizer side
* Create a playable .ART file from the EMG signals to send to the Synthesizer - send signals from face to play sound

# Final Completion: Best Case Scenario
* Find a way to send information to the Python Wrapper on the Synthesizer side
* Create a Python Wrapper for the C++ to catch the EMG signals and run from the generated .ART file from the EMG team, send lines of .ART information to the C++ to be played dynamically (prove that the Synthesizer can work with the correct input from the EMG side)

# Links
###[Wiki Home](https://git.eecs.ku.edu/d050h296/speechbot/wikis/home)
###[KU Github](https://git.eecs.ku.edu/d050h296/speechbot)

#Mascot

![From the Disney Pixar Movie Wall-e](https://nibcorrigan.files.wordpress.com/2011/01/wall-e.jpg)