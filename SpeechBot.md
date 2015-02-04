# SpeechBot Members

## [Shannon Bisges](https://github.com/sebisges)
### Experience:
Work as an intern in multiple areas:
* Embedded software
* ios applications
* Experienced in Git protocols
* Relevant Languages: C, C++, Haskell, Scheme, Ruby

### Interest in Project:
* Dynamic optimization to speed up processing
* EMG/BMI interface
* Learning and utilizing Python
* Creating a GUI mapped to the vocal tract

## [Josh Collins](https://github.com/joshcollins1008)
### Experience:
* Double majoring in Linguistics.
* Proficient Languages: C, C++, Python, Haskell and Scheme

### Interest in Project: 
* Interested in working on the Speech Synthesizer. 
* Future applications in speech synthesis and recognition.

## [Derrick Harms](https://github.com/dharms)
### Experience:
* Work for EECS Web Development
* Languages: Python (Django), JavaScript, various SQL, Ruby on Rails

### Interest in Project:
* Machine learning
* Using real-time data from muscle signals to do cool stuff

##[Jamie Robinson](https://github.com/fjrobinson)
### Experience:
* Work as research assistant on Hotspot - Oracle’s Java Virtual Machine
* Experience bending production software to my will.
* Experience working in highly parallel environments.
* Interested in graphics, parallel programming, and other performance demanding aspects of computer science.
* Proficient Languages: C, C++, Java

### Interest in Project:
It is a unique project with a chance to do something new and challenging.

Interested in working on anything really in the project. The Speech Synthesizer seems to align with my interests more. Modifying the program to run in real time seems like an interesting challenge.

## [Colby Soden](https://github.com/ColbySoden)
### Experience:
2 summer internships:
* Summer 2013 at Garmin working on the PND software maintenance team
* Summer 2014 at Mass Metal LLC performing research and development for future projects and database work

Relevant Languages: C, C++, Scheme, Java, PHP, MySQL

Interest and focus on database management
	
### Interest in Project:
* It is a forward-thinking and unique project that will tie in many areas of computer science
* The possible impact of this project is substantial


##[Alec White](https://github.com/acwhite211)
### Experience:
* Machine Learning knowledge and experience in its application
* Proficient in Python and Java

### Interest in Project:
* Predictive analysis of time series data from EMG signals
* Working with unique data, and using it in novel ways

# Summary
The overall goal of this project is to generate speech vowel sounds based off of EMG input from vocal tract muscle movements. The project is separated into two parts for development purposes: the speech synthesizer and EMG Decoder.

# Definitions:
* Wav file/sound (.wav files): output, final product
* Vocal tract area functions (.vta files): equations used to map the area of the slices of the different points
* Articulatory data (.art files): a list of positions of the vocal tract, produced by the readings taken from the EMG sensors glued to a person’s face

# Speech Synthesizer:
The Synthesizer group will be working on placements of different muscles and using those to generate vowel sounds. This project will require the modification of an existing speech synthesizer (Maeda Model) to generate a real-time waveform. The Maeda model uses a flat file of articulation points to first generate cross sectional area of the different articulation points in the vocal tract. These area functions are then converted into a waveform.
	
The speech synthesis group will develop a way of sending articulation data in real time. The product will have first dynamically convert that data into the different area functions and then convert the area functions into a waveform. This calculation must occur with as small of a delay as possible. If the delay is over 100 ms then the waveform will become disfluent.


# EMG Decoder:
EMG stands for electromyography, and refers to the technique and technology for sensing the electrical activity of muscles in the body.  In this project, the movements of the muscles in the vocal tract will be recorded by surface-mounted electrodes on the face and jaw.  This data will be used to produce articulation data points which will be fed into the speech synthesizer.

The data is in a time series form, where each feature in the sample vector is an EMG value at a given time.  The goal of the EMG decoder is to take this time series data and predict the vocal settings (the normal input for the speech synthesizer) in real time.  The plan for achieving this is to use machine learning techniques.  The process will begin by obtaining training data on a single person.  Once enough training data is collected, feature extraction, fourier analysis, and other machine learning algorithms will be use to find that best possible predictions given the EMG data.  Note that our goal is not to generalize to a single model for multiple people, but instead create a model per person.  This is common for problems involving EMG signals because generalizing is extremely difficult due to the differences from person to person.

# State of the Field:
Current speech synthesizers utilize a concatenative model of speech synthesis. Speech sounds are produced by several smaller sounds called units concatenated together to generate an approximated target sound. All unit sounds are stored in databases ready to be accessed by a synthesizer. A notable technology that uses this method is SIRI. The industry view of speech synthesis is that concatenative  model is “good enough” and development of new synthesis methods has slowed.

Speech recognition is typically done through the analysis of the different formant frequencies produced during natural speech. The change of these frequencies can be used to distinguish between vowel and consonant sounds. The combination of these sounds, taking into account expected pauses, can be used to recognize what people are saying. However, these frequencies are easily interrupted by background noise. This makes speech recognition a complex problem.

A significant amount of work has been done with EMG data. There is a group in Germany that is currently producing text based on the EMG of different mouth muscles moving. We will be focusing on interpreting what sounds are being made based on muscle positions.  Though our project will use the data in a different way (using the muscle positions themselves to produce a sound), some of the same techniques will be usable.

#Impact:
By accomplishing a proof of concept for EMG inputs to an articulatory speech synthesizer in a dynamic fashion it would prove that this type of input is feasible for future applications.

Due to the unique method of acquisition, this model could be used as another form of artificial speech for people who are unable to produce speech sounds themselves. By taking in muscle signals, this model would also be usable by any user with muscle mobility, no matter the language. Instances where concatenative speech is used, as with Apple’s Siri and Stephen Hawking’s voice modulator, the sound bytes are modified and ordered according to what makes sense for the user’s language. With articulatory speech, the output is modeled off of electrical signals within the muscles. This synthesis model is not limited by having to be abstracted through a specific language. All training data will be targeted towards an individual so that their specific speech patterns can be predicted and replicated based off their movements.

There are also several business applications for this project. People, such as those who have had a laryngectomy where the larynx, or part of it, is removed, could use this device to produce their long-lost voice. Currently, those unable to produce any noise are required to cover their neck in order to “speak” in a raspy or hoarse voice or utilize a speech device that vibrates an implanted artificial valve externally allowing a minor form of speech through synthesized voice box vibration. Once again, the advantage of this method is that an articulatory synthesizer will produce sound based off their own patterns which is preferable over the current text based synthesis.

Other forms of applications for this model of speech synthesization would impact a more everyday aspect of communication. An articulatory EMG-based model could be used to allow people to speak to one another without making a sound, called “silent speech.” Using silent speech, messages could be transmitted during presentations or movies in a more socially acceptable way. There could also be several intelligence or military operations applications in the far future allowing operatives to not only communicate silently, but be able to transmit articulatory data over a network rather than a complex waveform. 

Most speech recognition software or communication relies on interpreting a waveform. The EMG-to-Synthesizer method of speech recognition cannot be interrupted by external noises due to the input method. Taking the input from a person’s facial muscles allows for users to communicate in loud environments, such as a concert, where typical microphones would be overwhelmed by the external noise. By utilizing a different input method users could “record” notes, utilize their device’s voice command features, or send vocal messages to others without needing to find a quiet place so the device can accurately read their voice.

The connection to EMGs is a leading step to Brain-to-Machine Interface. Once sensing technology becomes more sensitive and brain wave sensors can be easily utilized without an invasive procedure required to physically place sensors within a person’s skull, the work done with EMG signals can be incorporated as a stepping-stone into BMI. Programs created with signal input would be able to adapt to the newer technologies easily allowing quicker production to begin in Brain-to-Machine Interface.

# Lab Time
Wednesday 1pm - 3pm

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
###[KU Github](https://git.eecs.ku.edu/d050h296/speechbot)

#Mascot

![From the Disney Pixar Movie Wall-e](https://nibcorrigan.files.wordpress.com/2011/01/wall-e.jpg)