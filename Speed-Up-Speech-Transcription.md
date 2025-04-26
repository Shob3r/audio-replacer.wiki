Audio Replacer contains an optional function to transcribe the voice contents of an audio file to text, which is extremely helpful for files longer than a few seconds. However, out of the box, it's extremely slow. You will need to install either Vulkan or the CUDA runtime to increase transcription speed

## Option 1: Vulkan
Everyone can download and install Vulkan for improved transcription time. I have seen transcriptions go from 15-20 seconds for a 5s long file to around 5-8. Not the greatest, but it does the job

Download and install the latest Vulkan runtime [here](https://vulkan.lunarg.com/sdk/home#windows) (You will want to download the "Runtime installer". avoid installing the SDK as that's only meant for software developers using Vulkan)

To install, simply click the "I agree" button. Everything else will be handled from there by the installer
![image](https://github.com/user-attachments/assets/c130d63b-b3eb-46cf-9f95-f5ad100b1954)


## Option 2: CUDA
This is the fastest option available, but it is only available for those that are using an NVIDIA GPU and for those willing to use up a few extra gigabytes of storage on their computer. Transcription times range in the fractions of a second.

Download the network installer [here](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=11&target_type=exe_network)

When installing CUDA, select the custom installation option

![image](https://github.com/user-attachments/assets/7dd3539f-9f6f-4d4a-b75c-12dff6a1d362)

Uncheck everything except for the cuda runtime (Including the ones that got cut off in the screenshot, the CUDA installer window can't be resized)

![image](https://github.com/user-attachments/assets/e65049dc-4afd-4810-8a93-b1601f13175c)



## Extra Tip: Restart your PC
Transcription speed changes may not take effect until you restart your computer after installing either Vulkan or CUDA. Shouldn't take long for a reboot!!