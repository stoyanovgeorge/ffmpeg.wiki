### Check for corruptions
You can check a stream for errors with the following command: 
```
ffmpeg -v error -i corrupted_input.ts -f null - &> corruptions.log
```
This command will check the corrupted_input.ts stream and save all the errors in the corruptions.log in the same directory.

### Fix corrupted streams

You can fix the stream corruptions using the following command: 
```
ffmpeg -i corrupted_input.ts -map 0 -ignore_unknown/-copy_unknown -c copy fixed.ts
```
This will take the corrupted input stream and fix the corruption in the output fixed.ts.<br>
By default ffmpeg is grabbing only the first video and audio stream, so in case you want to transfer all streams you have to use the `-map 0` option. The `-ignore_unkown` option should ignore the unrecognized streams and drop them from the output, while `-copy_unknown` will copy them. Unfortunately these two options were not working properly on my ffmpeg v.3.3.3. 