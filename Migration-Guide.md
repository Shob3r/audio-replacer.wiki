## Migrating from 3.x to 4.x
Just run this command in a command prompt or PowerShell window:
```batch
move %USERPROFILE%\audio-replacer %AppData%\audio-replacer
```

## Migrating from 4.x <= 4.2 to 4.x >= 4.3
After updating, go to settings and click the "repair dependencies" button. This will download a new, smaller version of FFMpeg. 

If you also installed the Whisper speech-to-text data, run this command in a command prompt or PowerShell window and click on the "download speech transcription data" after restarting audio replacer:
```batch
del %APPDATA%\audio-replacer\bin\whisper.bin
```