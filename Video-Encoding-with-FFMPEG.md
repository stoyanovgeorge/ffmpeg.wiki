# Video Encoding
There are many video codecs existing and in use in the real world. Here there are described only the most widely used codecs, which also provide good quality/bandwidth ration.

### H.264 Encoding
The H.264 is by far the most used codec nowadays and it is also known as MPEG-4 part 10 and it is broadly supported by most of the today's decoding devices. The syntax of the encoding command using ffmpeg is:
```
ffmpeg -i <source> \
-c:v libx264 -an -preset ultrafast -crf 20 -pix_fmt yuv422p <output>
```
where: <br>
**-i** defines the path to the input video file<br>
**-c:v libx264** - defines the codec used for encoding the video<br>
**-an** - defines that the output should not have audio. For audio you can use also `-c:a copy` or encode the audio as well<br>
**-preset** - defines the preset. The slower the preset the better the output video quality is but also the longer the encoding process takes. The possible presets are: **ultrafast**, **superfast**, **veryfast**, **faster**, **fast**, **medium**, **slow**, **slower**, **veryslow ** and **placebo**. The placebo preset helps at most ~1% compared to the veryslow preset at the cost of a much higher encoding time. It's diminishing returns: veryslow helps about 3% compared to the slower preset, slower helps about 5% compared to the slow preset, and slow helps about 5-10% compared to the medium preset.<br>
**-crf** - defines the constant rate factor. This method allows the encoder to attempt to achieve a certain output quality for the whole file when output file size is of less importance. This provides maximum compression efficiency with a single pass. Each frame gets the bitrate it needs to keep the requested quality level. The downside is that you can't tell it to get a specific filesize or not go over a specific size or bitrate. The range of the quantizer scale is 0-51: where 0 is lossless, 23 is default, and 51 is worst possible. A lower value is a higher quality and a subjectively sane range is 18-28. Consider 18 to be visually lossless or nearly so: it should look the same or nearly the same as the input but it isn't technically lossless. The range is exponential, so increasing the CRF value +6 is roughly half the bitrate while -6 is roughly twice the bitrate. General usage is to choose the highest CRF value that still provides an acceptable quality. If the output looks good, then try a higher value and if it looks bad then choose a lower value.<br>
**-pix_fmt** - defines the used pixel format. By default the pixel format is set to YUV 422 Progressive or yuv422p but you can also use different formats. <br><br>

You can encode the video lossless using constant rate factor **crf = 0** The fastest way to encode it is using the ultrafast preset: `ffmpeg -i input -c:v libx264 -preset ultrafast -crf 0 output.mkv`and the preset which will provide you with the best compression is using the veryslow preset: `ffmpeg -i input -c:v libx264 -preset veryslow -crf 0 output.mkv`

##### Frame Rate conversion

By default when transcoding a video the frame rate will be reported by mediainfo as variable, in order to fix that you can add `-x264opts force-cfr` which will fix the frame rate.

##### GoP size

Another useful option is the definition of the gop-size. This can be done using another x264 options: `-x264opts keyint=1` This will create a video with only I-frames. The `keyint=xxx` - determines the maximum distance between I-frames. The recommended default key interval is 250.

##### Interpolated video

When encoding interpolated video make sure to add the two flags: `-flags +ilme+ildct`. So a standard transcoding line in FFMPEG for creation interpolated PAL CBR TS file with fixed frame rate is:
```
ffmpeg -i input.mp4 \
        -fflags genpts \
        -c:v libx264 -r 50 -s 720:576 \
        -flags +ilme+ildct -top 1 \
        -x264opts keyint=250:nal-hrd=cbr:force-cfr:keyint=100:min-keyint=100 \
        -b:v 50M -minrate:v 50M -maxrate:v 50M -muxrate 70M -bufsize:v 130M -pcr_period 35 \
        -c:a aac -ac 2 -b:a 128k \
        -f mpegts output.ts
```
**-fflags genpts** - generates missing PTS if the DTS is present, this will recreate your packet timestamps<br>
**keyint** - defines the GoP (group of pictures) size in frames, or how many P and B frames you will have in between the I-frames, the higher keyint the better encoding quality but this will also increase the decoding time. It is considered to be a good practice to have around 2 seconds of GoP (2 * 50fps = 100fps), which represents a good compromise<br>
**min-keyint** - defines if the GoP will be open or closed, if the min-keyint = keyint then we have closed GoP. Usually it is good idea to have open GoP and give the encoder to decide when to insert I-frames, sometimes when you have a sudden frame change the encoder is inserting another I-frame but this is also reducing the quality of the encoding. <br>
**ilme flag** - forces interlaced motion estimation <br>
**ildct flag** - use interlaced DCT (discrete cosine transform)<br>
**top 1** - sets the output to top field first. Usually in PAL standard the interlaced video is using top-field first. The interlaced SD content in DVD on the other hand is using bottom field first. <br>
**-pcr-period 35**- is setting the PCR cycling time to 35ms. By default the PCR cycling time should be less than 40ms, so 35 or even lower value should be fine. <br>
**nal-hrd=cbr**	set the hypothetical reference decoder (HRD) to CBR and pack the bitstream to the specified bitrate
##### Color transformation, multiplexing and color conversion and image conversion (Complex case)

```
ffmpeg -analyzeduration 100M -probesize 100M \
       -loop 1 -i image.jpg -i left.wav -i right.wav \
       -map 0 -map 1 -map 2 \
       -c:v libx264 -pix_fmt yuv422p10le -coder 0 -t 12 -r 50 \
       -x264opts keyint=1:intra-refresh=1:force-cfr \
       -color_primaries 1 -color_trc 1 -colorspace 1 \
       -c:a copy \
       video.mxf
```
So this command will create a new video.mxf file consisting three streams, a static picture for the video, and two mono channels left.wav and right.wav. The different settings here are: <br>
**-map 0/1/2** - streams mapping of all three streams into the output file<br>
**-coder 0** - disabling of the CABAC encoder. CABAC is the default entropy encoder used by x264. Though somewhat slower on both the decoding and encoding end, it offers 10-15% improved compression on live-action sources and considerably higher improvements on animated sources, especially at low bitrates.<br>
**-r 50** - frame rate<br>
**keyint=1** - create a video with only I-frames<br>
**intra-refresh=1** - create IDR frames<br>
**force-cfr** - force the frame rate to be constant<br> 
**-color_primaries 1 - color_trc 1 - colorspace 1** - force the output to be encoded in BT.709 colorspace<br>
**-pix_fmt yuv422p10le** - force the pixel format to be 4:2:2 with 10 bits<br>

##### CBR Encoding

```
$ ffmpeg -i <input> \
-c:v libx264 -x264opts nal-hrd=cbr \
-b:v 30M -minrate:v 30M -maxrate:v 30M -muxrate 35M -bufsize:v 25M \
-c:a aac -ac 2 -b:a 128k \
-f mpegts <output>
```

So this command will create completely CBR TS from an input file. Here it is important the video bitrate (b:v) to be equal to the video maximal and minimal video bitrate, the muxrate has to be 10-15% higher than the set video bitrate including the audio bitrate and the buffsize to be around 70% of the video bitrate. This command will create a CBR TS with 10-15% of stuffing.<br> 

If you get `dts < pcr, TS is invalid` error, you should increase the size of the muxrate.  

**Note**: For more information you can refer to [X264 Encoding Guide](https://trac.ffmpeg.org/wiki/Encode/H.264 "X264 Encoding Guide")
### H.265 Encoding
The H.265 encoding algorithm is the successor of H.264 encoding and it promises almost twice bandwidth reduction for achieving the same video quality. Unfortunately this is also related to much slower encoding process. There are currently two codecs available for H.265 and Kvazaar. x265 is by far more popular than Kvazaar.
##### x265 Encoding
The syntax of the x265 command is exactly the same as the x264 command so you can refer to the above [section](https://github.com/stoyanovgeorge/ffmpeg/wiki/Video-Encoding-with-FFMPEG#h264-encoding "H264 Encoding Guide"). Usage:
```
ffmpeg -i <source> \
-c:v libx265 -an -preset ultrafast -crf 20 -pix_fmt yuv422p <output>
```
##### Kvazaar Encoding

Kvayaar is an open-source HEVC encoder licensed under LGPLv2.1. Kvazaar is not yet finished and does not implement all the features of HEVC. Compression performance will increase as we add more coding tools. The syntax of kvazaar is very similar to x264 but you can also use the kvazaar encoder:

```
ffmpeg -i <input> \
-c:v libkvazaar -an -preset ultrafast -lossless -o <output>
```
where:<br>
**-c:v libkvazaar** - defines the encoding library<br>
**-an** - cuts the audio from the encoding <br>
**-preset ultrafast** - defines the preset<br>
**-lossless** - defines that we want to encode the video lossless, without losing any data<br>
**-o** - sets the output path<br>
You can also use the built-in kvazaar encoder stand alone. Here is an example command:

```
kvazaar -i <input> \
--input-res <width>x<height> --preset <preset> --gop xxx -n xxx --lossless --no-psnr \
-o <output>
```
where:<br>
**-i <input>** - specifies the path to the input file<br>
**--input-res <width>x<height>** - specifies the resolution in pixels of the input file <br>
**--preset <preset>**  - defines the used preset. <br>
**--gop xxx** - defines the GoP structure of the encoding. 0: disabled or X: B-frame pyramid of length X<br>
**-n xxx** - specifies the number of frames to code<br>
**--lossless** - specifies lossless encoding of the content <br>
**--no-psnr** - disables the PSNR calculation <br>
**-o <output>** - defines the path to the output file <br>

#### x265 CBR Encoding

Unfortunately I didn't find a way to create CBR ts output here. This is the command which is creating the closest to CBR bitrate:

```
ffmpeg -i <input> \
-c:v libx265 -b:v 25M -muxrate 30M \
-x265-params strict-cbr=1:vbv-bufsize=25000:vbv-maxrate=25000 \
-c:a aac -ac 2 -b:a 128k \
-f mpegts <output.ts>
```

where you pass the following x265 parameters: <br>
**- muxrate** to set the rate of the multiplex. <br>
**-b:v** to set the video bitrate <br>
**strict-cbr=1** to force the use of CBR encoding<br>
**vbv-bufsize** to set the size of the video buffer in Kbps<br>
**vbv-maxrate**  to set the maximal video bitrate in Kbps<br>

In this case the output TS file will be 30Mbps and approximately 5Mbps of it will be stuffing bits. Please note that all parameters passed after the `-x265-params` should be separated with **:**<br> 

If you get `dts < pcr, TS is invalid` error, you should increase the size of the muxrate.  

### VP9 Encoding
VP9 is an open and royalty free[1] video coding format developed by Google. VP9 is a successor to VP8 and competes with MPEG's High Efficiency Video Coding (HEVC/H.265).
Usage:
```
ffmpeg -i <source> \
-c:v libvpx-vp9 -pass 1 -b:v 10000K -threads 8 -speed 4 -an \
<output.webm>

```
The command is very similar to x264 encoding the differences are: <br>
**-c:v libvpx-vp9** - defines the used encoding library<br>
**-pass** - defines a single pass encoding<br>
**-b:v** - specifies the target bitrate of encoding. This parameter is completely optional.<br>
**-threads** - defines the number of threads which to be allocated to the encoding process. Please note that the number of threads for Intel CPU's is 2 times the number of the CPU cores. So for examle if you have a quad core and you want to allocate all ressources to the encoding the number of threads should be 8.<br>
**-speed 4** - tells VP9 to encode really fast, sacrificing quality. Useful to speed up the first pass. Speed 1 is a good speed vs. quality compromise. Produces output quality typically very close to speed 0, but usually encodes much faster.<br>

**Note**: Please note that the recommended container of files encoded with VP9 is webm.

### FFV1 Encoding


### References:
[Comparison of Video Codecs and Containers](http://download.das-werkstatt.com/pb/mthk/info/video/comparison_video_codecs_containers.html "Video Codecs Comparison")<br>
[List of YUV Formats](http://www.fourcc.org/yuv.php "List of YUV Formats")<br>
[Comparison of Container Formats](http://www.digitizationguidelines.gov/guidelines/video_reformatting_compare.html "Comparison of Container Formats")<br>
[X264 Encoding Guide](https://trac.ffmpeg.org/wiki/Encode/H.264 "X264 Encoding Guide")<br>
[X265 Commands](http://x265.readthedocs.io/en/default/cli.html "X265 Encoding Guide")<br>
[x264 FFmpeg Options Guide](https://sites.google.com/site/linuxencoding/x264-ffmpeg-mapping "x264 FFmpeg Options Guide")<br>
[Kvazaar - Open Source HEVC Encoding Library GitHub Project](https://github.com/ultravideo/kvazaar "Kvazaar GitHub")<br>
[Kvazaar Official Webpage](http://ultravideo.cs.tut.fi/#encoder "Kvazaar Official Webpage")<br>
[VP9 Compression Guide](https://sites.google.com/a/webmproject.org/wiki/ffmpeg/vp9-encoding-guide "VP9 Compression Guide")<br>
[VP9 Encoder Parameters](https://www.webmproject.org/docs/encoder-parameters/ "VP9 Encoder Parameters")<br>
[VP9 vs. H.264 vs. H.265 Comparison](https://blogs.gnome.org/rbultje/2015/09/28/vp9-encodingdecoding-performance-vs-hevch-264/ "VP9 vs. H.264 vs. H.265")<br>
[FFV1 Video Encoding](https://trac.ffmpeg.org/wiki/Encode/FFV1 "FFV1 Video Encoding")<br>
[FFMPEG Presets Github](https://github.com/joeyblake/FFmpeg-Presets "FFMPEG Precompiled Presets")<br>
[HW Acceleration](https://trac.ffmpeg.org/wiki/HWAccelIntro "HW Acceleration")<br>
