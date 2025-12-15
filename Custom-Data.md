# Custom Effects
Audio Replacer comes bundled with FFMpeg, an audio/video manipulation library, which enables you to apply custom pitch and audio effects to your recordings after completed

## Available Effects
Audio Replacer uses a custom audio-only version of FFMpeg that includes all plugins found [here](https://ffmpeg.org/ffmpeg-filters.html) except for Whisper 

## Accessing/Editing custom filters
To access the Effect Editor, you must have a project loaded

## Migration from Pre-5.0
Audio Replacer 5.0 and onwards implements projects, a feature which allowed for per-project pitch and effect filters rather than a singular global pitch and effect file. You **are not** able to directly import Audio Replacer 4.3.2 or lower global pitch and effect files to Audio Replacer 5.0 as the way they are stored is fundementally different compared to older versions. The best option is to re-make from scratch
