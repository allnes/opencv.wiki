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

> ms: I think it is not necessary to document all command-line options here

Go to folder `path_to_opencv_build/bin/`

Find executable file `example_cpp_gstreamer_pipeline`

To run the sample, you need to use the following keys:

| Keys             | What is it doing         | Supported parameters  | Default parameters   | 
| ---------------- | ------------------------ | --------------------- | -------------------- |
| -m --mode        | Select codeс type        | decode, encode        | -                    |
| -p --pipeline    | Select a pipeline with a <br> specific plugin | default, gst-basic, <br> gst-vaapi, gst-libav, <br> ffmpeg  | default |
| -ct --container  | Select container <br> to read/write | mp4, mov, avi, mkv | mp4 |
| -cd --codec      | Selects a specific codec <br> for recording / reading | h264, h265, mpeg2, <br> mjpeg, vp8 | h264|
| -f --file --path | path to the video file <br> for creating / reading | -  | -  |
| -vr --resolution | select resolution video <br> for encoding | 720p, 1080p, 4k | 720p |
| --fps            | select frame per seconds <br> for encoding | fps > 0 | 30 |
| -fm --fast       | When this key is added, <br> measurements are taken <br> in fewer frames | -  | - |

#### Example

<pre>./example_cpp_gstreamer_pipeline -m=decode -p=gst-vaapi -fm -ct=avi -cd=h264 -f=morning.avi
./example_cpp_gstreamer_pipeline -m=encode -fps=24 -vr=4k -p=gst-libav -ct=mkv -cd=h265 -f=/doc/home_video.avi
</pre>

> ms: table with some results should be added