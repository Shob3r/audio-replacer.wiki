# Get Started
Installing Audio Replacer for the first time is very straightforward. This page will give a quick summary on how to install this application

## Software Requirements
To Install Audio Replacer, you must have the following:
- An x64 CPU. If you don't know what that means & your computer isn't 20-25 years old, you meet this requirement
- Windows 10 Version 22H2 (Latest version as of writing) or any version of Windows 11
- ~100mb of storage on your computer
- Administrator privileges on the computer you are trying to install the application to

## Install the software certificate
Audio Replacer is built on the Windows App SDK (WinUI3), which will require you to install the software signing certificate for the application before installing; otherwise it will not install. You may download the software certificate [here](https://github.com/lemons-studios/audio-replacer/releases/download/3.1.1/LemonStudiosCert.cer).

>[!NOTE]
>You only have to import the software signing certificate on your first install to a computer. Updates can be installed without following these steps

>[!CAUTION]
>Do **NOT** install software certificates from people you do not trust, as they can lead to security issues on your computer. If you would like to install from source code, you may do so by following the instructions on the repository README

To install the certificate, follow these steps:
1. Open the file you downloaded (should be a .cert)
2. Under the Window that just opened, click "Install Certificate". A new window should pop up after clicking

<img src="https://github.com/user-attachments/assets/39224d1e-e82a-40d7-a4a8-4b2af26baebe">

3. Set the store location to be the "Local Machine"

![image](https://github.com/user-attachments/assets/2ff0e3e8-dd26-488c-8aae-9a1d8eb5c81a)


4. Place the certificate inside of the "Trusted People" store. After doing so, you may spam the next button until you are out of the setup

![image](https://github.com/user-attachments/assets/beec6b88-a1b3-4a55-aace-215384b1964a)



## Install
Once the certificate import successfully completes, you may download and install the application! Just open the installer and click the "Install" button. The latest release of the application can be found [here](https://github.com/lemons-studios/audio-replacer/releases/latest). Install may take some time depending on internet connection

![image](https://github.com/user-attachments/assets/16c4f936-208c-4d5a-be7c-875d8ec54e0c)

## Post-Install
During the first launch of the application, you will likely receive a popup letting you know that the "required dependencies are not installed" (Unless you have them installed because you are a more advanced user). All you have to do if you see this message is to click the "Download Dependencies" button and sit back while it downloads the required dependencies.

![image](https://github.com/user-attachments/assets/fb5aff49-782c-4938-8a06-336cb8fc1834)

## Troubleshooting
### Some icons are missing
This issue occurs when the icon font used by the Windows App SDK isn't installed on your computer. You may download the font from [here](https://aka.ms/SegoeFluentIcons).

### App will not install/launch
Install the certificate in the correct location. it must be stored in the "Trusted People" store under the "Local Machine" store location. any other location and combination will not work. If you are sure that this certificate is installed, open an issue [here](https://github.com/lemons-studios/audio-replacer/issues)

## Dependency Information
As of writing, this application only requires [FFMpeg](https://ffmpeg.org) as a runtime dependency. The latest stable [Gyan.dev](https://www.gyan.dev/ffmpeg/builds/) build will be downloaded upon installing