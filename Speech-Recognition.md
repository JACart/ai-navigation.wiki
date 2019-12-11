# Overview
Speech Recognition is run through a node called speech_recognition_core.py in the cart_endpoints/scripts folder. It is in charge of listening to the microphone and translating what it hears into a string that is then either passed to networking for selecting a location or used to execute a variety of commands. THIS NODE REQUIRES AN INTERNET CONNECTION, as it uses google services to do its speech to text conversion.

# Dependencies
## OpenPose
- (This will be updated when somebody has a chance to go through it and record steps in detail but here is a general guide) 
- Follow the online guide for installing
- Install for python in general and specifically version 2.7 (the python version ROS uses) in the CMAKE GUI
- Install for CUDA in the CMAKE GUI
- (Just google how to install openpose for python 2.7 and it should help). 

## Pip Installables
- pip2.7 install --user pyaudio
- pip2.7 install --user wave
- pip2.7 install --user SpeechRecognition
- pip2.7 install --user python-vlc
- pip2.7 install --user gtts

## Launching Speech Recognition
- rosrun cart_endpoints speech_recognition_core.py
- It will then be listening for you to say something, it uses the default microphone for the computer, typically any external microphone then if none available the internal microphone.
- The keyword to activate commands is "Auto Cart" like how you say "hey google" or "alexa"
- Current commands include "hello", "help", "emergency", "resume", "cancel", etc.

