## Introduction

In this experiment, performance (encoding and decoding video files) and ease of use of the OpenCV library for CPU and iGPU were studied. For this purpose, the libraries libva (VA-API) and libav (FFmpeg) were used. libav was used for processing on CPU, because OpenCV does not support hardware acceleration on iGPU with libav. And to build a heterogeneous pipeline (CPU + iGPU), you needed a libva library and GStreamer framework with VA-API.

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

## Benchmark tool

This is a program with which you can create a pipeline for encoding and decoding a video file and see the processing performance of frames per second.

Find the source code for this program [here](https://github.com/opencv/opencv/blob/master/samples/cpp/gstreamer_pipeline.cpp)

### Building the tool 

This benchmark is part of the OpenCV library, so building a library is required to build the benchmark  with a parameter _BUILD_EXAMPLES_, _WITH_GSTREAMER_, _WITH_FFMPEG_ that the coding modes work correctly.

<pre>cmake -D BUILD_EXAMPLES=ON -D WITH_GSTREAMER=ON -D WITH_FFMPEG=ON path_to_opencv_source
make -j4</pre>

### Using the tool

For the experiment we used containers (mkv, mp4, mov, avi) 
and codecs (mpeg2, mpeg4, h264, h265, mjpeg, vp8).
Some of combinations of media codec - media container 
did not work well in our environment or worked with limitations.
The following configurations are not working:

| container    |     codec         |  pipeline |  mode  |
|:------------:|:-----------------:|:---------:|:------:|
|    mkv       |     mjpeg         | gst-libav | decode |
|    all       |  mpeg4 / mjpeg    | gst-vaapi | decode |
|    mp4       |      vp8          |    all    | decode |
|    avi       |      h265         |    all    |   all  |
|    all       | h264 / h265 / vp8 | gst-libav | encode |
|  mp4 /  mov  |     mpeg2         |    all    | encode |

#### Basic mode

***

GStreamer default decode pipeline looks like this
<pre>VideoCapture capture(file_name, CAP_GSTREAMER);
...
Mat frame;
capture >> frame;
...
</pre>

and its call in the benchmark program

```./example_cpp_gstreamer_pipeline -m=decode -p=default -fm -f=morning.avi```

***

GStreamer default encode pipeline looks like this
<pre>VideoWriter writer(file_name, CAP_GSTREAMER, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);
...
Mat frame;
writer  << frame;
...
</pre>

and its call in the benchmark program

```./example_cpp_gstreamer_pipeline -m=encode -p=default -cd=h264 -vr=1080p -fps=30 -f=morning.avi```

***

FFmpeg default decode pipeline looks like this
<pre>VideoCapture capture(file_name, CAP_FFMPEG);
...
Mat frame;
capture >> frame;
...
</pre>

and its call in the benchmark program

```./example_cpp_gstreamer_pipeline -m=decode -p=ffmpeg -fm -f=morning.avi```

***

FFmpeg default encode pipeline looks like this
<pre>VideoWriter writer(file_name, CAP_FFMPEG, VideoWriter::fourcc('H','2','6','4'), 30, Size(1920, 1080), true);
...
Mat frame;
writer  << frame;
...
</pre>

and its call in the benchmark program

```./example_cpp_gstreamer_pipeline -m=encode -p=ffmpeg -cd=h264 -vr=1080p -fps=30 -f=morning.avi```

***

#### Advanced mode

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

## Results

In this topic, the results of the work of the pipelines are presented. Unit of measure - fps.
Used video resolution - 1920x1080.

We used Ubuntu 17.10 64-bit with a CPU - Intel® Core™ i5-6600 CPU @ 3.30GHz × 4 and a iGPU - Intel® HD Graphics 530 (Skylake GT2), as well as 16Gb RAM

boost = fps(vaapi) / max{ fps(gst_libav), fps(ffmpeg) }

| container/codec  (dec/enc) | gstreamer-default | gstreamer-libav | gstreamer-vaapi |  ffmpeg | CPU + iGPU vs. CPU |
|:--------------------------:|:-----------------:|:---------------:|:---------------:|:-------:|:------------------:|
|          mkv/mpeg2         |       76/70       |      266/81     |     198/124     | 244/106 |     x0.74/x1.17    |
|          mkv/h264          |       58/74       |      126/-      |      59/193     |  158/51 |     x0.37/x3.78    |
|          mkv/h265          |        65/-       |      185/-      |       65/-      |  255/-  |       x0.26/-      |
|          mkv/mjpeg         |        -/85       |      -/238      |      -/216      |   -/72  |       -/x0.91      |
|           mkv/vp8          |       68/61       |      226/-      |      68/124     |  309/12 |    x0.22/x10.33    |
|        mp4/mov/mpeg2       |       111/-       |      343/-      |      364/-      |  258/-  |       x1.06/-      |
|        mp4/mov/h264        |       57/48       |      167/-      |     376/194     |  169/51 |      x2.2/x3.8     |
|        mp4/mov/h265        |        66/-       |      233/-      |      391/-      |  256/-  |       x1.5/-       |
|        mp4/mov/mjpeg       |        -/82       |      -/241      |      -/223      |   -/72  |       -/x0.93      |
|          avi/mpeg2         |       144/71      |      306/81     |     328/123     | 243/106 |     x1.07/x1.16    |
|          avi/h264          |       60/74       |      140/-      |     373/185     |  159/50 |      x2.4/x3.7     |
|          avi/mjpeg         |        -/84       |      -/230      |      -/252      |   -/73  |       -/x1.1       |
|           avi/vp8          |       68/60       |      299/-      |     386/115     |  309/12 |     x1.3/x9.58     |

**Conclusions:** hardware encoding and decoding on iGPU are in most cases better than encoding and decoding the FFmpeg library (If libraries support the decoding and the encoding type)

> ms: it is better to state that performance can be increased by moving some decoding/encoding tasks to GPU
> ms: and that it can be achieved by writing manual GStreamer pipelines
