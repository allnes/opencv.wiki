## Introduction 

This example shows the performance (frame per second) of video encoding and decoding for such libraries as FFmpeg and Intel libva (VA-API). It is expected that Intel libva will be faster than FFmpeg.

VAAPI (Video Acceleration API) is an open-source library and API specification, which provides access to graphics hardware acceleration capabilities for video processing. The following are currently supported in VAAPI for Intel graphics cards.

More information about [FFmpeg](https://www.ffmpeg.org/) and [VA-API](https://01.org/vaapi).

## Used infrastructure for benchmark

| Unit type        | Value               |
| ---------------- | ------------------- |
| Operating system | Ubuntu 17.10 64-bit |
| CPU              | Intel Core i5-6600  |
| iGPU             | Intel HD Graphics 530 <br> Skylake GT2 |

## Install libraries

You can use the apt package management tools to update your local package index. Afterwards, you can download and install gstreamer's programs:

#### Install GStreamer

``` sudo apt install libgstreamer1.0-dev ```

#### Install plugins
<pre>sudo apt install gstreamer1.0-plugins-good libgstreamer-plugins-good1.0-dev
sudo apt install gstreamer1.0-plugins-base libgstreamer-plugins-base1.0-dev
sudo apt install gstreamer1.0-plugins-bad libgstreamer-plugins-bad1.0-dev</pre>

#### Install Libav (FFmpeg) library
<pre>sudo apt install gstreamer1.0-libav
sudo apt install libavcodec-dev</pre>

#### Install VA-API library

```sudo apt install gstreamer1.0-vaapi```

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

|       |      container     |      |       | mkv |      |       | mp4 |      |       | avi |      |       | mov |
|:-----:|:------------------:|:----:|:-----:|:---:|:----:|:-----:|:---:|:----:|:-----:|:---:|:----:|:-----:|:---:|
| codec |  pipeline library  | 720p | 1080p |  4k | 720p | 1080p |  4k | 720p | 1080p |  4k | 720p | 1080p |  4k |
| mpeg2 |      gst-vaapi     |  417 |  198  |  66 |  739 |  363  | 102 |  734 |  362  | 101 |  738 |  365  | 102 |
|       |       ffmpeg       |  549 |  244  |  69 |  593 |  258  |  69 |  547 |  244  |  69 |  592 |  258  |  69 |
| mpeg4 |      gst-vaapi     |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |
|       |       ffmpeg       |  751 |  321  |  82 |  763 |  325  |  82 |  754 |  322  |  82 |  762 |  325  |  82 |
|  h264 |      gst-vaapi     |  138 |   59  |  20 |  753 |  376  | 102 |  746 |  374  | 102 |  756 |  375  | 102 |
|       |       ffmpeg       |  493 |  158  |  68 |  556 |  169  |  68 |  500 |  159  |  69 |  558 |  169  |  68 |
|  h265 |      gst-vaapi     |  129 |   66  |  22 |  775 |  391  | 103 |   x  |   x   |  x  |  761 |  388  | 105 |
|       |       ffmpeg       |  543 |  255  |  77 |  552 |  256  |  76 |   x  |   x   |  x  |  554 |  254  |  77 |
| mjpeg |      gst-vaapi     |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |
|       |       ffmpeg       |  421 |  188  |  51 |  422 |  190  |  51 |  424 |  190  |  51 |  422 |  190  |  51 |
|  vp8  |      gst-vaapi     |  187 |   68  |  19 |   x  |   x   |  x  |  774 |  386  | 105 |  769 |  387  | 106 |
|       |       ffmpeg       |  712 |  309  |  81 |   x  |   x   |  x  |  715 |  309  |  82 |  738 |  316  |  81 |

#### Encode table result
'x' - is not supported pipeline

|       |      container     |      |       | mkv |      |       | mp4 |      |       | avi |      |       | mov |
|:-----:|:------------------:|:----:|:-----:|:---:|:----:|:-----:|:---:|:----:|:-----:|:---:|:----:|:-----:|:---:|
| codec |  pipeline  library | 720p | 1080p |  4k | 720p | 1080p |  4k | 720p | 1080p |  4k | 720p | 1080p |  4k |
| mpeg2 |      gst-vaapi     |  207 |  123  |  x  |   x  |   x   |  x  |  225 |  123  |  x  |   x  |   x   |  x  |
|       |       ffmpeg       |  242 |  106  |  x  |   x  |   x   |  x  |  244 |  106  |  27 |   x  |   x   |  x  |
| mpeg4 |      gst-vaapi     |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |
|       |       ffmpeg       |  253 |  111  |  29 |   x  |   x   |  x  |  256 |  112  |  29 |  257 |  112  |  29 |
|  h264 |      gst-vaapi     |  321 |  193  |  56 |  342 |  194  |  59 |  309 |  185  |  55 |  312 |  183  |  56 |
|       |       ffmpeg       |  111 |   51  |  14 |  111 |   51  |  14 |  111 |   51  |  14 |  111 |   51  |  14 |
|  h265 |      gst-vaapi     |  119 |   69  |  23 |  118 |   70  |  22 |   x  |   x   |  x  |  116 |   69  |  22 |
|       |       ffmpeg       |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |   x  |   x   |  x  |
| mjpeg |      gst-vaapi     |  462 |  216  |  59 |  415 |  223  |  58 |  447 |  252  |  58 |  416 |  225  |  57 |
|       |       ffmpeg       |  160 |   72  |  18 |  161 |   72  |  19 |  162 |   72  |  19 |  161 |   72  |  19 |
|  vp8  |      gst-vaapi     |  165 |  124  |  36 |  157 |  108  |  37 |  162 |  115  |  37 |  161 |  110  |  37 |
|       |       ffmpeg       |  28  |   12  |  3  |   x  |   x   |  x  |  28  |   12  |  3  |  28  |   12  |  3  |