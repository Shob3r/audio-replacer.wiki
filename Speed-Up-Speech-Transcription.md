You may notice that when using the downloaded speech-to-text model, the time it takes for it to process any file can take anywhere upwards of 10+ seconds. This guide aims to show steps on how to fix that by allowing the application to process this on the GPU.

## Benefits of processing on the GPU
GPUs (Graphics cards) have been specifically designed to perform multiple actions at the same time, rather than the CPU, which can only do one action on a given processor at any time. While GPUs were specifically created for game rendering, this an extremely useful property that can be used when using AI models

## Option 1: Nvidia CUDA (Best Speed Improvements)
If you have an Nvidia GPU from the last 14 years, You should use this. In my testing, transcription speeds for a 5 second long file went from 8-10 seconds to fractions of a second
### Requirements  
- An NVIDIA Gpu from [this list](https://developer.nvidia.com/cuda-gpus#collapse4) (Basically any Nvidia GPU that is or is newer than the 400 series)
- 3gb of storage

### Download CUDA
You can download the latest version of CUDA [here](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64). I would suggest downloading the network installer rather than the local installer

![image](https://github.com/user-attachments/assets/791bceac-fb5e-4e3a-b406-adda2649f46a)

### Install CUDA
When in the setup, accept the license and then select "Custom (Advanced)" for installation options. Clicking "Express" would overwrite your (likely newer) GPU drivers with an older version.

![image](https://github.com/user-attachments/assets/324a89c2-7868-4ed3-8bd4-6e887fa63b10)

Under "Custom installation options", disable everything except for CUDA

![image](https://github.com/user-attachments/assets/d316462d-394c-4b0e-99f6-eb156de90698)

You can now proceed with setup as usual. Downloading all data will take a while depending on internet speed, so just sit back and relax

## Option 2: Vulkan (Some Speed Improvements)
The option anyone without an Nvidia GPU should use. In my testing, It took about 5 seconds to process a 5 second long audio file
### Requirements
- A dedicated graphics card/built-in CPU graphics that support Vulkan (Most devices released after 2017 support Vulkan). You can check if your graphics device is supported by checking [this list](https://vulkan.gpuinfo.org/)
- Latest graphics drivers from your GPU manufacturer (Latest drivers are likely already installed from Windows Update)
- ~50mb of storage space

### Download and install Vulkan
You can download the Vulkan runtime [here](https://sdk.lunarg.com/sdk/download/1.4.304.0/windows/VulkanRT-1.4.304.0-Installer.exe). Once installed, Audio replacer should automatically be using Vulkan when transcribing files. Installing the runtime doesn't need instructions from me; you only have to click a few buttons on the setup!

