# Dependencies
There are several Python dependencies that need to be installed, a list of dependencies as well as the functionality the provide, and commands to install follows.

* **bitstruct** - bitstruct allows us to pack control variables(speed, angle, etc) into a packed binary structure that can be sent to an Arduino.
* **opencv2** - Python binding for OpenCV, OpenCV helps provide various computer vision tools.
* **numpy** - Scientific computing package used in various math heavy nodes throughout the system.
* **scikit-learn** - Machine Learning toolkit.
* **socketio** - For network communication between systems.
* **pyaudio** - Audio Input/Output library.
* **wave** - Library for dealing with WAV sound format files.
* **gTTS** - Google Text To Speech API.
* **SpeechRecognition** - Python library for speech recognition.
* **networkx** - Graph utility library used for self-driving maps.

Command for installing all of these dependencies:

> pip install bitstruct opencv-python numpy scikit-learn python-socketio pyaudio gTTs SpeechRecognition networkx 

# Autoware
Autoware is an autonomous vehicle framework that provides autonomous driving functionality. It is used on this project purely for localization, and building pointcloud maps from bag files.
Setup should be followed here: [Autoware Setup](Autoware-Setup)

# Speech Recognition
The cart uses speech recognition to allow the passenger to interface with the vehicle through voice.
Setup should be followed here: [Speech Recognition](Speech-Recognition)

# Pose Tracking
The cart keeps track of its passenger to determine whether the passenger is in the cart or not, and safely if so.
Setup should be followed here: [Pose Tracking](Pose-Tracking)

