## Introduction 

In this experiment, two libraries (Libva (VA-API) and FFmpeg) are compared for encoding and decoding performance using GStreamer plug-ins.

**FFmpeg** is a free software project, the product of which is a vast software suite of libraries and programs for handling video, audio, and other multimedia files and streams.

**VAAPI (Video Acceleration API)** is an open-source library and API specification, which provides access to graphics hardware acceleration capabilities for video processing. The following are currently supported in VAAPI for graphics cards.

More information about [FFmpeg](https://www.ffmpeg.org/) and [VA-API](https://01.org/vaapi).

## Install libraries

You can use the apt package management tools to update your local package index. Afterwards, you can download and install gstreamer's programs:

#### Used infrastructure for benchmark

| Unit type        | Value               |
| ---------------- | ------------------- |
| Operating system | Ubuntu 17.10 64-bit |
| RAM              | 16Gb                |
| CPU              | Intel® Core™ i5-6600 CPU @ 3.30GHz × 4 |
| iGPU             | Intel® HD Graphics 530 (Skylake GT2) |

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

This benchmark is part of the OpenCV library, so building a library is required to build the benchmark  with a parameter _BUILD_EXAMPLES_, _WITH_GSTREAMER_, _WITH_FFMPEG_ that the coding modes work correctly.

<pre>cmake -D BUILD_EXAMPLES=ON -D WITH_GSTREAMER=ON -D WITH_FFMPEG=ON path_to_opencv_source
make -j4</pre>


## Use sample
#### Run custom pipeline

Source code for custom pipeline [this](https://github.com/opencv/opencv/blob/master/samples/cpp/gstreamer_pipeline.cpp)

What are the pipelines?

|    name   |              decode pipeline              |               encode pipeline               |
|:---------:|:-----------------------------------------:|:-------------------------------------------:|
|  default  |         opencv's default pipeline         |          opencv's default pipeline          |
| gst-basic | src -> matroskademux -> decodebin -> sink |       src -> x265enc -> qtmux -> sink       |
| gst-vaapi |  src -> qtdemux -> vaapidecodebin -> sink |  src -> vaapih264enc -> matroskamux -> sink |
| gst-libav |   src -> avidemux  -> avdec_vp8 -> sink   | src -> avenc_mpeg2video -> avimux -> sink |
|   ffmpeg  |          opencv's ffmpeg pipeline         |           opencv's ffmpeg pipeline          |

##### Example for run custom pipeline:
<pre>./example_cpp_gstreamer_pipeline -m=decode -p=gst-vaapi -fm -ct=avi -cd=h264 -f=morning.avi
./example_cpp_gstreamer_pipeline -m=encode -fps=24 -vr=4k -p=gst-libav -ct=mkv -cd=h265 -f=/doc/home_video.avi
</pre>

#### Example for default pipeline
<pre>VideoCapture capture_gst(file_name, CAP_GSTREAMER);
VideoCapture capture_ffmpeg(file_name, CAP_FFMPEG);

VideoWriter writer_gst(file_name, CAP_GSTREAMER, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);
VideoWriter writer_ffmpeg(file_name, CAP_FFMPEG, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);

Mat frame;
capture_gst    >> frame;
capture_ffmpeg >> frame;
writer_gst     << frame;
writer_ffmpeg  << frame;
</pre>

## Table results
In this topic, the results of the work of the pipelines are presented. Unit of measure - fps.
Used video resolution - 1920x1080.

### Support tables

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

boost = fps(vaapi) / fps(ffmpeg)

#### Decode - MKV container

| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg |   vp8  |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:------:|
|     gst-vaapi    |   198  |    x   |   59   |   66   |    x   |   68   |
|    <b>ffmpeg     | <b>244 | <b>321 | <b>158 | <b>255 | <b>188 | <b>309 |
|       boost      |  0.81  |    x   |  0.37  |  0.26  |    x   |  0.22  |

#### Decode - MP4\MOV container

| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg | vp8 |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:---:|
|     gst-vaapi    | <b>363 |    x   | <b>376 | <b>391 |    x   |  x  |
|    <b>ffmpeg     |   258  | <b>325 |   169  |   256  | <b>190 |  x  |
|       boost      |   1.4  |    x   |   2.2  |   1.5  |    x   |  x  |

#### Decode - AVI container

| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg | vp8 |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:---:|
|     gst-vaapi    | <b>362 |    x   | <b>374 |   x  |    x   | <b>386 |
|    <b>ffmpeg     |   244  | <b>322 |   159  |   x  | <b>190 |   309  |
|       boost      |   1.5  |    x   |   2.4  |   x  |    x   |   1.3  |

#### Encode - MKV container

| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg |   vp8  |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:------:|
|     gst-vaapi    | <b>123 |    x   | <b>193 | <b>69 | <b>216 | <b>124 |
|     <b>ffmpeg    |   106  | <b>111 |   51   |   x   |   72   |   12   |
|       boost      |   1.2  |    x   |   3.8  |   x   |    3   |  10.3  |


#### Encode - MP4\MOV container

| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg | vp8 |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:---:|
| pipeline \ codec | mpeg2 | mpeg4 |  h264  |  h265 |  mjpeg |   vp8  |
|     gst-vaapi    |   x   |   x   | <b>194 | <b>70 | <b>223 | <b>108 |
|     <b>ffmpeg    |   x   |   x   |   51   |   x   |   72   |    x   |
|       boost      |   x   |   x   |   3.8  |   x   |   3.1  |    x   |


#### Encode - AVI container

| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg | vp8 |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:---:|
|     gst-vaapi    | <b>123 |    x   | <b>185 |   x  | <b>252 | <b>115 |
|     <b>ffmpeg    |   106  | <b>112 |   51   |   x  |   72   |   12   |
|       boost      |   1.2  |    x   |   3.6  |   x  |   3.5  |   9.6  |

**Conclusions:** hardware encoding and decoding on iGPU are in most cases better than encoding and decoding the FFmpeg library (If libraries support the decoding and the encoding type)