MTVE is still actively developed and has multiple limitations.

### 1. Maximum number of participants
Currently MTVE allows up to 5 participant in one room.

### 2. Browser settings
MTVE needs access to the camera and microphone. Recordings and/or videocommunication can be buggy if the permission is granted during a conversation. It is highly recommended to adjust the permissions beforehand.
In order to process local recordings Automatic downloads needs to be enabled. (Chrome: This can be combined with the download bubble chrome://flags/ -> Enable download bubble -> Enable in order to minimize visual 
impact for participants). MTVE can be used in oTree experiments and is showcased [here](https://github.com/MaXLab-OVGU/MTVE/wiki/oTree-&-zTree-Integration). This implementation was tested using Chrome (Version 115.0.5790.102). The website permissions need to be changed to 
allow Pop-ups and redirects 

### 3. Video resolution and FPS
Please be aware that video resolution as well as FPS and the combination of both depends on the camera being used. The selected resolution and FPS are only relevant for the individual local recordings and 
not for the combined video.

### 4. Combined video
Be aware that the combined video may not function correctly, i.e. the video starts late and/or is cut off. The individual local recordings are saved with the correct video length.

### 5. Local recording
The communication window/tab must stay open until the preset time is elapsed. The local recording is cancelled if the window/tab is closed before the endscreen. 
The endscreen will indicate wheter the local recording upload was successful. The windows/tab can be closed afterwards.

### 6. Transcription

The generated transcription output can contain errors regarding the correct sequence of conversations. This is caused by how the model determines the start and end time of each sequence. This can be fixed by manually going through the transcription and change the start time to the correct order and rearrange by start time.
The transcription model is set to use German as default language. This can be changed in the config.py located in the Transcription dictionary. The language can be set to a specific language or be detected dynamically.



