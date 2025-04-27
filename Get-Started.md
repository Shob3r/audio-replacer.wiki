# Get Started
Installing Audio Replacer for the first time is very straightforward. This page will give a quick summary on how to install this application

## Software Requirements
To Install Audio Replacer, you must have the following:
- An x64 CPU. If you don't know what that means & your computer isn't 25 years old, you meet this requirement
- Windows 10 Version 22H2 (Latest version as of writing) or any version of Windows 11
- 140-300MB of system storage available + 150MB if you are downloading the speech-to-text data

## Install
To install Audio Replacer, Simply navigate to the [releases page](https://github.com/lemons-studios/audio-replacer/releases/latest). If you are using an Nvidia GPU and plan on using the optional speech-to-text functionality, download the "stable-nvidia" installer. If not, download the "stable" version

### Advanced Setup Options
The third page of the setup includes some options to import pitch/effect files and toggle the speech-to-text processor. You may continue setup without touching any of these options, but for those who need to know, these are what the options do:
- Import Pitch/Effect data: imports a json file to use with FFMpeg when recording files. these values can be set in the recording tab of the application
- Enable speech-to-text processing: Downloads a machine learning model that will show the transcript of the current file you are on. No data is sent anywhere (as it runs completely locally), and I'd suggest using it. If you do download it, make sure to follow the steps [here](https://github.com/lemons-studios/audio-replacer/wiki/Speed-Up-Speech-Transcription) to speed up transcription times as much as possible