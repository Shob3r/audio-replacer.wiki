## If you are updating from a version below 4.0:
Extra application data has moved from ``%UserProfile%\audio-replacer`` to ``%AppData%\audio-replacer``. As of audio replacer 4.3.2, this process is done automatically

## If you are updating from a version below 4.2:
Gyan.dev FFMpeg full build has been replaced with the essentials build. To get this new version, go to the app settings and click on the "repair dependencies" option. No action is required if you are updating to 4.3.2 or above

## If you are updating from a version below 4.3:
Whisper.Net model has been replaced with a model that reduces its size by 100Mb. You will have to manually delete the old model and re-download in the settings page. The model is located at ``%AppData%\audio-replacer\bin\whisper.bin``

## If you are updating from a version below 4.3.1:
Gyan.Dev FFMpeg has been replaced with an even smaller version version of FFMpeg that I created. Manual re-download is required, like in 4.2.0. No action is required if you are updating to 4.3.2 or above

## If you are updating from a version below 4.3.2
FFMpeg has been removed from extra application data and is now bundled with the app on install. Furthermore, I have reduced executable size even more since 4.3.1. This process is done automatically and the old executable will be deleted on update.

Because of the removal of FFMpeg, the Whisper.Net binary will be moved to the root of the extra application data folder (rather than being located in the bin/ subdirectory) and the bin/ subdirectory will be deleted