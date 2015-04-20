# **Environment**

The environment requirements to correctly install and deploy liveMediaStreamer.
* Ubuntu 14.04 x64
* g++4.8 compiler
* It is highly recommended to uninstall _apt_ versions of:
    * Libav libraries (libavutil, libavformat, libavcodec, libavfilter, libavdevice, libswscale, libavresample)
    * OpenCV (libopencv-dev)
    * LiveMedia (liblivemedia-dev)
    * x264 (libx264-dev)

NOTE: default (and recommended) installation path is _/usr/local/_

# **Third-party libraries**
## FFMPEG
**Basic dependencies**

    sudo apt-get update
    sudo apt-get -y install git cmake autoconf automake build-essential libass-dev libgpac-dev \
    libsdl1.2-dev libtheora-dev libtool libva-dev libvdpau-dev libvorbis-dev libx11-dev \
    libxext-dev libxfixes-dev pkg-config texi2html zlib1g-dev libcppunit-dev yasm

**x264**

sudo apt-get install libx264-dev

**libmp3lame**

    sudo apt-get install libmp3lame-dev

**libopus**

    sudo apt-get install libopus-dev

**libvpx**

    sudo apt-get install libvpx-dev

**libfdk_aac**

    sudo apt-get install libfdk-aac-dev

**FFMPEG**

    wget http://ffmpeg.org/releases/ffmpeg-2.5.4.tar.bz2
    tar xjvf ffmpeg-2.5.4.tar.bz2
    cd ffmpeg-2.5.4
    ./configure --extra-libs="-ldl" --enable-gpl --enable-libass --enable-libtheora --enable-libvorbis \
    --enable-libx264 --enable-nonfree --enable-shared --enable-libopus --enable-libmp3lame \
    --enable-libvpx --enable-libfdk_aac
    make
    sudo make install

## OpenCV
    sudo apt-get install libopencv-dev opencv-data

## Live555
    wget http://www.live555.com/liveMedia/public/live555-latest.tar.gz
    tar xaf live555-latest.tar.gz
    cd live
    ./genMakefiles linux-with-shared-libraries 
    make
    sudo make install

## Log4cplus
    sudo apt-get install liblog4cplus-dev

## Tinyxml2
    sudo apt-get install libtinyxml2-dev

# **Live Media Streamer**

**liveMediaStreamer**

If you installed _ffmpeg_ or _live555_ on custom directories, you can add _--with-ffmpeg_ and _--with-livemedia_ respectively to the _./autogen.sh_ call in order to set the paths where _livemediastreamer_ build will look for them.

    git clone https://github.com/ua-i2cat/livemediastreamer.git
    cd livemediastreamer
    ./autogen.sh
    make
    sudo make install

You can now follow up with the [[Deployment-guide|Deployment-guide]]