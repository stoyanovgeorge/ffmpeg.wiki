# How to Cut Video in FFMPEG

### FFMPEG Command
```
ffmpeg -noaccurate_seek -ss 00:00:45.0 -i <input> -to 00:02:00.0 -c copy output.mp4

```
This will cut the video between 45 seconds and 2 minutes, so the output video will be 1:15 minutes long: <br>
-noaccurate_seek - will cut the video from the first I-frame after the set starting time, so this is not frame/time accurate cut, but will make the video playable <br>
-ss - defines the start of the recording <br>
-t - defines the duration of the recording in seconds <br>
-to - defines the end of the recording <br>

### References:
[https://trac.ffmpeg.org/wiki/Seeking](https://trac.ffmpeg.org/wiki/Seeking "How to Cut Video in FFMPEG")
