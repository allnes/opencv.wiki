## Introduction

> ms: we wanted to compare CPU and GPU video decoding performance/usability using interfaces provided by OpenCV
> ms: we used FFMpeg for CPU processing (OpenCV does not support HW acceleration with FFmpeg yet)
> ms: we used GStreamer for both CPU and GPU processing by customizing processing pipeline
> ms: for HW acceleration we use VA-API via GStreamer plugin

In this experiment, two libraries (Libava (VAAPI) and FFmpeg) are compared for software and hardware encoding and decoding using GStreamer plug-ins.

**FFmpeg** is a free software project, the product of which is a vast software suite of libraries and programs for handling video, audio, and other multimedia files and streams.

**VAAPI (Video Acceleration API)** is an open-source library and API specification, which provides access to graphics hardware acceleration capabilities for video processing.

More information about [FFmpeg](https://www.ffmpeg.org/) and [VA-API](https://01.org/vaapi).

## Install libraries

You can use the apt package management tools to update your local package index. Afterwards, you can download and install gstreamer's programs:

#### Install GStreamer plugins
<pre>sudo apt install libgstreamer1.0-dev \
gstreamer1.0-plugins-good libgstreamer-plugins-good1.0-dev \
gstreamer1.0-plugins-base libgstreamer-plugins-base1.0-dev \
gstreamer1.0-plugins-bad libgstreamer-plugins-bad1.0-dev \
gstreamer1.0-libav \
gstreamer1.0-vaapi
</pre>

#### Install Libav (FFmpeg) library
```sudo apt install libavcodec-dev```

## Building benchmark tool

> ms: this section should be slightly restructured:
>    ## Benchmark tool -> what is it? where is it?
>    ### Building the tool -> small instruction
>    ### Using the tool -> examples of command line, supported codecs, major parameters - mode
>    #### Basic mode -> passing filename to OpenCV
>    #### Advanced mode (custom GStreamer pipeline) -> passing pipeline description to OpenCV

This benchmark is part of the OpenCV library, so building a library is required to build the benchmark  with a parameter _BUILD_EXAMPLES_, _WITH_GSTREAMER_, _WITH_FFMPEG_ that the coding modes work correctly.

<pre>cmake -D BUILD_EXAMPLES=ON -D WITH_GSTREAMER=ON -D WITH_FFMPEG=ON path_to_opencv_source
make -j4</pre>


## Use sample
### Run custom pipeline

Source code for custom pipeline [this](https://github.com/opencv/opencv/blob/master/samples/cpp/gstreamer_pipeline.cpp)

What are the pipelines?

### Default pipelines has the form

> ms: we wanted to add command line paramter needed to enable each mode

- GSatreamer default pipeline looks like this
<pre>VideoCapture capture(file_name, CAP_GSTREAMER);
VideoWriter writer(file_name, CAP_GSTREAMER, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);

...
Mat frame;
capture >> frame;
writer  << frame;
...
</pre>

- FFMpeg default pipeline looks like this
<pre>VideoCapture capture(file_name, CAP_FFMPEG);
VideoWriter writer(file_name, CAP_FFMPEG, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);

...
Mat frame;
capture >> frame;
writer  << frame;
...
</pre>

### Custom pipelines has the form

_**For decode**_:

<pre>// pipeline = src -> demux -> decode -> sink
VideoCapture capture(pipeline, CAP_FFMPEG);

...
Mat frame;
capture >> frame;
...
</pre>

| pipeline  | decode plugin                |
|-----------|------------------------------|
| gst-basic | decodebin                    |
| gst-vaapi | vaapidecodebin               |
| gst-libav | avdec_h264, avdec_mpeg4, ... |

_**For encode**_:

<pre>// pipeline = src -> encode -> mux -> sink
VideoWriter writer(pipeline, CAP_FFMPEG, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);

...
Mat frame;
writer  << frame;
...
</pre>

| pipeline  | encode plugin                  |
|-----------|--------------------------------|
| gst-basic | x264enc, mpeg2enc, vp8enc ...  |
| gst-vaapi | vaapih264enc, vaapih265enc ... |
| gst-libav | avenc_h264, avenc_mpeg4, ...   |

##### Example for run custom pipeline:
<pre>./example_cpp_gstreamer_pipeline -m=decode -p=gst-vaapi -fm -ct=avi -cd=h264 -f=morning.avi
./example_cpp_gstreamer_pipeline -m=encode -fps=24 -vr=4k -p=gst-libav -ct=mkv -cd=h265 -f=/doc/home_video.avi
</pre>

## Table results

> ms: this section should be called 'Results'

In this topic, the results of the work of the pipelines are presented. Unit of measure - fps.
Used video resolution - 1920x1080.

### Used infrastructure for benchmark

> ms: this section should be compacted to a single line

| Unit type        | Value               |
| ---------------- | ------------------- |
| Operating system | Ubuntu 17.10 64-bit |
| RAM              | 16Gb                |
| CPU              | Intel® Core™ i5-6600 CPU @ 3.30GHz × 4 |
| iGPU             | Intel® HD Graphics 530 (Skylake GT2) |

### Support tables

> ms: I think this section could be presented in simple text form:
>
>   Some of combinations of media codec - media container did not work well in our environment or worked with limitations. For example mjpeg video in matroska container did not work in several configurations.
>   ... etc

**yes** - supported by; **+/-** - requires further experiments; **no** - not supported

#### Decode - MKV container

| pipeline \ codec | mpeg2 | mpeg4 | h264 | h265 | mjpeg | vp8 |
|:----------------:|:-----:|:-----:|:----:|:----:|:-----:|:---:|
|      default     |  yes  |  yes  |  yes |  yes |  yes  | yes |
|     gst-basic    |  yes  |  yes  |  yes |  yes |  yes  | yes |
|     gst-libav    |  yes  |  yes  |  yes |  yes |   no  | yes |
|     gst-vaapi    |  yes  |   no  |  yes |  yes |   no  | yes |
|      ffmpeg      |  yes  |  yes  |  yes |  yes |  yes  | yes |

#### Decode - MP4\MOV container

| pipeline \ codec | mpeg2 | mpeg4 | h264 | h265 | mjpeg |         vp8         |
|:----------------:|:-----:|:-----:|:----:|:----:|:-----:|:-------------------:|
|      default     |  yes  |  yes  |  yes |  yes |  yes  |  no(mp4) \ yes(mov) |
|     gst-basic    |  yes  |  yes  |  yes |  yes |  yes  |  no(mp4) \ yes(mov) |
|     gst-libav    |  yes  |  yes  |  yes |  yes |  yes  |  no(mp4) \ yes(mov) |
|     gst-vaapi    |  yes  |   no  |  yes |  yes |   no  |  no(mp4) \ yes(mov) |
|      ffmpeg      |  yes  |  yes  |  yes |  yes |  yes  |  no(mp4) \ yes(mov) |

#### Decode - AVI container

| pipeline \ codec | mpeg2 | mpeg4 | h264 | h265 | mjpeg | vp8 |
|:----------------:|:-----:|:-----:|:----:|:----:|:-----:|:---:|
|      default     |  yes  |  yes  |  yes |  no  |  yes  | yes |
|     gst-basic    |  yes  |  yes  |  yes |  no  |  yes  | yes |
|     gst-libav    |  yes  |  yes  |  yes |  no  |  yes  | yes |
|     gst-vaapi    |  yes  |   no  |  yes |  no  |   no  | yes |
|      ffmpeg      |  yes  |  yes  |  yes |  no  |  yes  | yes |

#### Encode - MKV container

| pipeline \ codec | mpeg2 | mpeg4 | h264 | h265 | mjpeg | vp8 |
|:----------------:|:-----:|:-----:|:----:|:----:|:-----:|:---:|
|      default     |  yes  |  yes  |  yes |  +/- |  yes  | yes |
|     gst-basic    |  yes  |  +/-  |  yes |  yes |  yes  | yes |
|     gst-libav    |  yes  |  yes  |  no  |  no  |  yes  |  no |
|     gst-vaapi    |  yes  |  +/-  |  yes |  yes |  yes  | yes |
|      ffmpeg      |  yes  |  yes  |  +/- |  +/- |  yes  | yes |

#### Encode - MP4\MOV container

| pipeline \ codec | mpeg2 | mpeg4 | h264 | h265 | mjpeg | vp8 |
|:----------------:|:-----:|:-----:|:----:|:----:|:-----:|:---:|
|      default     |   no  |  +/-  |  +/- |  +/- |  +/-  | +/- |
|     gst-basic    |   no  |  +/-  |  yes |  yes |  yes  | yes |
|     gst-libav    |   no  |  yes  |  no  |  no  |  yes  |  no |
|     gst-vaapi    |   no  |  +/-  |  yes |  yes |  yes  | yes |
|      ffmpeg      |   no  |  +/-  |  yes |  +/- |  yes  | +/- |

#### Encode - AVI container

| pipeline \ codec | mpeg2 | mpeg4 | h264 | h265 | mjpeg | vp8 |
|:----------------:|:-----:|:-----:|:----:|:----:|:-----:|:---:|
|      default     |  yes  |  yes  |  yes |  no  |  yes  | yes |
|     gst-basic    |  yes  |  +/-  |  yes |  no  |  yes  | yes |
|     gst-libav    |  yes  |  yes  |  no  |  no  |  yes  |  no |
|     gst-vaapi    |  yes  |  +/-  |  yes |  no  |  yes  | yes |
|      ffmpeg      |  yes  |  yes  |  yes |  no  |  yes  | yes |

### Tables result

> ms: we wanted to make table with modes in columns and several selected container-codec combinations in rows
> ms: each cell can contain both decode and encode performance
> ms: last column can show achieved max performance gain achieved by moving processing to GPU
> ms: values used for relative performance computation can be marked **bold**
> ms: it is better to use markdown `**word**` format for **bold** text
>                 default-ffmpeg     default-gstreamer     gst-vaapi     gst-libav    GPU vs CPU
> avi/mpeg2          xxx / xxx           xxx / xxx                                       x0.8
> avi/h264                                                                               x1.4
> mp4/h264
> mp4/h265
> mkv/h264
> mkv/h265
> mkv/vp8

boost = fps(vaapi) / fps(ffmpeg)

#### Decode - MKV container

| pipeline \ codec |  mpeg2 |  h264  |  h265  |   vp8  |
|:----------------:|:------:|:------:|:------:|:------:|
|     gst-vaapi    |   198  |   59   |   66   |   68   |
|    <b>ffmpeg     | <b>244 | <b>158 | <b>255 | <b>309 |
|       boost      |  0.81  |  0.37  |  0.26  |  0.22  |

#### Decode - MP4\MOV container

| pipeline \ codec |  mpeg2 |  h264  |  h265  |
|:----------------:|:------:|:------:|:------:|
|     gst-vaapi    | <b>363 | <b>376 | <b>391 |
|    <b>ffmpeg     |   258  |   169  |   256  |
|       boost      |   1.4  |   2.2  |   1.5  |

#### Decode - AVI container

| pipeline \ codec |  mpeg2 |  h264  |   vp8  |
|:----------------:|:------:|:------:|:------:|
|     gst-vaapi    | <b>362 | <b>374 | <b>386 |
|    <b>ffmpeg     |   244  |   159  |   309  |
|       boost      |   1.5  |   2.4  |   1.3  |

#### Encode - MKV container

| pipeline \ codec |  mpeg2 |  h264  |  mjpeg |   vp8  |
|:----------------:|:------:|:------:|:------:|:------:|
|     gst-vaapi    | <b>123 | <b>193 | <b>216 | <b>124 |
|     <b>ffmpeg    |   106  |   51   |   72   |   12   |
|       boost      |   1.2  |   3.8  |    3   |  10.3  |


#### Encode - MP4\MOV container

| pipeline \ codec |  h264  |  mjpeg |
|:----------------:|:------:|:------:|
|     gst-vaapi    | <b>194 | <b>223 |
|     <b>ffmpeg    |   51   |   72   |
|       boost      |   3.8  |   3.1  |


#### Encode - AVI container

| pipeline \ codec |  mpeg2 |  h264  |  mjpeg |   vp8  |
|:----------------:|:------:|:------:|:------:|:------:|
|     gst-vaapi    | <b>123 | <b>185 | <b>252 | <b>115 |
|     <b>ffmpeg    |   106  |   51   |   72   |   12   |
|       boost      |   1.2  |   3.6  |   3.5  |   9.6  |

**Conclusions:** hardware encoding and decoding on iGPU are in most cases better than encoding and decoding the FFmpeg library (If libraries support the decoding and the encoding type)

> ms: it is better to state that performance can be increased by moving some decoding/encoding tasks to GPU
> ms: and that it can be achieved by writing manual GStreamer pipelines
