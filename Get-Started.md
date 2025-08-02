## Install Audio Replacer
### Windows
Download the installer from the [Releases]() page. Updates will be installed automatically after user confirmation

### Linux
Depending on your Linux distribution, you have a variety of ways of installing the app. Listed below are all official supported methods of installing the app through a package manager.

Updates will be detected, but won't install automatically. You will have to use your package manager to update the app to the latest version
(TODO: Finish this page once I create these packages)
#### Snap

#### Flatpak

#### Arch Linux (AUR)

#### AppImage
Update detection is supported, but as AppImage files do not have some package manager system, you will have to manually update each new release from the releases page

#### Debian-based distributions (.deb installer)


## Migration v4.3.2 and below (Only applies to Windows users):
If you have custom pitch/effect data files you'd wish to transfer, you may import them in audio replacer 5.0 without issue:
1. Navigate to the settings page
2. Select "Import pitch/effect data file"
3. Navigate to the location of your data file(s). In Audio Replacer 4.3.2 and below, they are stored at ``%appdata%\audio-replacer\config\``

If you have installed CUDA or Vulkan to improve text transcription times, you can safely remove them due to 5.0 using cpu-based text transcription and due to audio replacer 5.0 being a lot faster in terms of text transcription times

You cannot carry over settings, as many options in there are not present in 5.0