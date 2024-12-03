# Custom Data
Audio Replacer has a built-in feature that allows you to add in pitch modification as well as additional audio filters to your recorded audio. This page aims to explain how to create and manage these files.

>[!IMPORTANT]
>Please ensure that your custom data files have valid syntax. not doing so will likely lead to the program crashing when trying to use said custom data. Do not submit an issue if the custom data doesn't work unless you are certain the custom data files should work.

## General Information
The custom data are stored in two separate files, both using the JSON (JavaScript Object Notation) format. These files are stored in "[User Home Path]/audio-replacer/config/".

## Importing Custom Data
If you are using this with multiple people, you may want to have the exact same pitch/effect data. You may import any JSON file you have downloaded by clicking on the import button in the custom data editor tab:

![image](https://github.com/user-attachments/assets/49e835f3-948c-46a6-accb-8b0e65935c5a)

## How to edit the custom data files
You can modify these files using the following methods:

1. Open the file manually through file explorer in a text editor of your choice (if you are doing this, I would recommend [Visual Studio Code](https://code.visualstudio.com). I would only recommend this option if you already know what you are doing with json)
2. Open the file in a text editor of your choice through the app settings (same recommendation as above)
3. Open the file through the Pitch Editor tab on the application (recommended for people who don't really understand JSON. This method is the simplest out of all of them however). You can switch which file you are editing through the dropdown located on the top right corner of the application

However you opened them, you should now have either the pitch or effects data open on your screen. This guide will be using the **Pitch Data** as general examples, except where otherwise specified

### Syntax
The data files (by default) have two square brackets. You will want to insert new data in the form of additional square brackets inside of them, like such:

![image](https://github.com/user-attachments/assets/3c5b8c92-9db7-46b0-bb27-f5d611f97754)

inside of the new segment of the file you have created, you may add your data to the file.

first, add in a value. if you are editing the Pitch Data file, this should be a multiplicative value based on how much higher or lower you want the output voice to be:

![image](https://github.com/user-attachments/assets/d222fe2b-709a-464b-a0f5-c267c5a8e9cd)

You also want to surround the value with double quotation marks.
You may also have noticied the comma in the file. The comma tells whatever is reading the file that there is more to the segment/file than just that. the last parts of a segment or file should not have commas.

Next, add a "Name". This will be whatever is displayed on the dropdown menu when you select the data you have created:

![image](https://github.com/user-attachments/assets/fe839625-c375-43f5-b38b-71593167cce5)

As mentioned above, do not insert a comma in the "Name" parameter

That's it! you're done!! Make sure to save the file before trying it out
If you want to create another item on the custom data you are editing, just add a comma to the end of the square braces you made and repeat all the steps above:

![image](https://github.com/user-attachments/assets/f873ae5f-35d8-47df-b1d1-409f9cebc886)

## Custom Effects Information
For custom audio effects, you will want to know how to use [FFMpeg](https://ffmpeg.org) before creating any data for it. You may follow the steps above, except replacing the value for a FFMpeg audio filter parameter list:

![image](https://github.com/user-attachments/assets/40c52893-c6d3-4d00-9ba6-ed03f43e65f6)

