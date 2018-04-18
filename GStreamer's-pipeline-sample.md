> ms: title can be rephrased to more generic form, for example "Video decoding/encoding performance"
> ms: some introduction should be added: what is this article about? what can we learn from it?

## Install libraries

> ms: I think this and next section can be joined into single "Building benchmark tool"
> ms: You should add a note with OS version on which experiments have been performed

You can use the apt package management tools to update your local package index. Afterwards, you can download and install gstreamer's programs:

#### Install GStreamer

> ms: it is better to use ``` (triple backticks) for code blocks
> ms: several following sections can be joined into a single command

<pre> sudo apt install libgstreamer1.0-dev </pre>

#### Install plugins
<pre>sudo apt install gstreamer1.0-plugins-good libgstreamer-plugins-good1.0-dev
sudo apt install gstreamer1.0-plugins-base libgstreamer-plugins-base1.0-dev
sudo apt install gstreamer1.0-plugins-bad libgstreamer-plugins-bad1.0-dev</pre>

#### Install Libav (FFmpeg) library
<pre>sudo apt install gstreamer1.0-libav
sudo apt install libavcodec-dev</pre>

#### Install VA-API library

> ms: libva-dev should not be needed

<pre>sudo apt install gstreamer1.0-vaapi
sudo apt install libva-dev</pre>

## Build sample

> ms: here should be noted that the application is part of OpenCV library and can be built with it
> ms: WITH_FFMPEG=ON should be also added

To build a sample you need to use an CMake with a parameter _BUILD_EXAMPLES_
<pre>cmake -D BUILD_EXAMPLES=ON -D WITH_GSTREAMER=ON path_to_opencv_source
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