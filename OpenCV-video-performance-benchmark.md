## Introduction 

In this experiment, two libraries (Intel libva (VA-API) and FFmpeg) are compared for encoding and decoding performance using GStreamer plug-ins.

VAAPI (Video Acceleration API) is an open-source library and API specification, which provides access to graphics hardware acceleration capabilities for video processing. The following are currently supported in VAAPI for Intel graphics cards.

More information about [FFmpeg](https://www.ffmpeg.org/) and [VA-API](https://01.org/vaapi).



## Install libraries

You can use the apt package management tools to update your local package index. Afterwards, you can download and install gstreamer's programs:

#### Used infrastructure for benchmark

| Unit type        | Value               |
| ---------------- | ------------------- |
| Operating system | Ubuntu 17.10 64-bit |
| CPU              | Intel Core i5-6600  |
| iGPU             | Intel HD Graphics 530 <br> Skylake GT2 |

#### Install GStreamer plugins
<pre>sudo apt install libgstreamer1.0-dev
sudo apt install gstreamer1.0-plugins-good libgstreamer-plugins-good1.0-dev
sudo apt install gstreamer1.0-plugins-base libgstreamer-plugins-base1.0-dev
sudo apt install gstreamer1.0-plugins-bad libgstreamer-plugins-bad1.0-dev
sudo apt install gstreamer1.0-libav
sudo apt install gstreamer1.0-vaapi
</pre>

#### Install Libav (FFmpeg) library
```sudo apt install libavcodec-dev```

## Building benchmark tool

This benchmark is part of the OpenCV library, so building a library is required to build the benchmark.

To build a library with benchmark you need to use an CMake with a parameter _BUILD_EXAMPLES_, _WITH_GSTREAMER_, _WITH_FFMPEG_
<pre>cmake -D BUILD_EXAMPLES=ON -D WITH_GSTREAMER=ON -D WITH_FFMPEG=ON path_to_opencv_source
make -j4</pre>


## Use sample
#### Run custom pipeline

Source code for custom pipeline [this](https://github.com/opencv/opencv/blob/master/samples/cpp/gstreamer_pipeline.cpp)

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

#### Decode table result
'x' - is not supported pipeline

|     container    |   mkv  |        |        |        |        |        |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:------:|
| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg |   vp8  |
|     gst-vaapi    |   198  |    x   |   59   |   66   |    x   |   68   |
|      ffmpeg      | <b>244 | <b>321 | <b>158 | <b>255 | <b>188 | <b>309 |
|       boost      |  0.81  |    x   |  0.37  |  0.26  |    x   |  0.22  |

|     container    |   mp4  |        |        |        |        |     |
|:----------------:|:------:|:------:|:------:|:------:|:------:|:---:|
| pipeline \ codec |  mpeg2 |  mpeg4 |  h264  |  h265  |  mjpeg | vp8 |
|     gst-vaapi    | <b>363 |    x   | <b>376 | <b>391 |    x   |  x  |
|      ffmpeg      |   258  | <b>325 |   169  |   256  | <b>190 |  x  |
|       boost      |   1.4  |    x   |   2.2  |   1.5  |    x   |  x  |

#### Encode table result
'x' - is not supported pipeline

|       |  container |  mkv  |  mp4  |  avi  |
|:-----:|:----------:|:-----:|:-----:|:-----:|
| codec |  pipeline  |       |       |       |
| mpeg2 |  gst-vaapi |  123  |   x   |  123  |
|       |   ffmpeg   |  106  |   x   |  106  |
| mpeg4 |  gst-vaapi |   x   |   x   |   x   |
|       |   ffmpeg   |  111  |   x   |  112  |
|  h264 |  gst-vaapi |  193  |  194  |  185  |
|       |   ffmpeg   |   51  |   51  |   51  |
|  h265 |  gst-vaapi |   69  |   70  |   x   |
|       |   ffmpeg   |   x   |   x   |   x   |
| mjpeg |  gst-vaapi |  216  |  223  |  252  |
|       |   ffmpeg   |   72  |   72  |   72  |
|  vp8  |  gst-vaapi |  124  |  108  |  115  |
|       |   ffmpeg   |   12  |   x   |   12  |