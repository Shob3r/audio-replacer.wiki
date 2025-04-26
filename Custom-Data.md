# Custom Data
Audio Replacer has a built-in feature that allows you to add in pitch modification as well as additional audio filters to your recorded audio. This page aims to explain how to create and manage these files.

>[!IMPORTANT]
>Please ensure that your custom data files have valid syntax. not doing so will likely lead to the program crashing when trying to use said custom data. Do not submit an issue if the custom data doesn't work unless you are certain the custom data files should work.

## General Information
The pitch filters and audio filters are stored in separate files located in %appdata%\audio-replacer\config (PitchData.json and EffectsData.json) and use the JSON (if you couldn't tell from the file name extension). This guide will attempt to get you used to basic JSON syntax, but it probably won't do the greatest job. I'd suggest doing some further research for this if the instructions are unclear

The audio filters use audio filter lists from FFMpeg. If you don't know anything about FFMpeg and how to write commands for it, I'd (again) suggest doing a bit of research and consulting the [list of filters](https://ffmpeg.org/ffmpeg-filters.html)

## Importing Custom Data
If you already have a list of pitch and effects filters (maybe someone else made them for you or you are continuing work on another computer), you can import custom data from the data editor page or when you are going through first time setup of the app:

**Import From Data Editor:**

![image](https://github.com/user-attachments/assets/54a26e94-d579-498c-9740-0ee25bd9e296)

**Import From Setup:**

![image](https://github.com/user-attachments/assets/39ab8ea8-9338-400c-824a-e8ed485126c4)

## How to add custom data profiles
First, add another set of square brackets (the "[" and "]" keys) and hit enter:

![image](https://github.com/user-attachments/assets/49ee18ed-4a55-4bdb-883b-c40c891e1780)

Inside of these new square brackets, add a value or filter list inside of some double quotation marks (This example uses the pitch data file, but the process is the same for audio effect filters, just with the filter list instead of a number value). Add a comma after the closing quotation mark:

![image](https://github.com/user-attachments/assets/a9fe87b8-f51f-4a89-beb7-cbe173fd6dca)

Next, create a new line and add in a name for this new pitch/effect profile. I'll use "Example":

![image](https://github.com/user-attachments/assets/86d2c3f8-2543-4c7a-ad9d-b24eaac707bd)

Finally, if you are going to add another pitch/effect profile, add a comma after the closing square bracket that holds the profile you created and repeat the first two steps. DO NOT add a comma after your last pitch profile, as it will cause the app to crash due to improper JSON syntax:

![image](https://github.com/user-attachments/assets/ad41cc82-3b79-41cc-aaad-24e517ccfb08)

That's it! after you're done, make sure to hit the save button (This will cause an app restart):

![image](https://github.com/user-attachments/assets/3fe9ab2c-d0f5-4d78-9ebd-16c4568fdb8b)




