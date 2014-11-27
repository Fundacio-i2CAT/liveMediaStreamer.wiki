# **Environment**

The environment requirements to correctly install and deploy liveMediaStreamer.
* Ubuntu 14.04 x64
* g++4.8 compiler

# **Third-party libraries**
## FFMPEG
### _Basic dependencies_
    sudo apt-get update
    sudo apt-get -y install git cmake autoconf automake build-essential libass-dev libgpac-dev \
    libsdl1.2-dev libtheora-dev libtool libva-dev libvdpau-dev libvorbis-dev libx11-dev \
    libxext-dev libxfixes-dev pkg-config texi2html zlib1g-dev
### _Yasm_
    wget http://www.tortall.net/projects/yasm/releases/yasm-1.3.0.tar.gz
    tar xzvf yasm-1.3.0.tar.gz
    cd yasm-1.3.0
    ./configure
    make
    make install

### _x264_
    wget http://download.videolan.org/pub/x264/snapshots/last_x264.tar.bz2
    tar xjvf last_x264.tar.bz2
    cd x264-snapshot
    ./configure --enable-shared
    make
    make install

### _libmp3lame_
    sudo apt-get install libmp3lame-dev

### _libopus_
    sudo apt-get install libopus-dev

### _libvpx_
    sudo apt-get install libvpx-dev

### _FFMPEG_
    wget http://ffmpeg.org/releases/ffmpeg-2.4.1.tar.bz2
    tar xjvf fffmpeg-2.4.1.tar.bz2
    cd ffmpeg-2.4.1
    ./configure --extra-libs="-ldl" --enable-gpl --enable-libass --enable-libtheora --enable-libvorbis \
    --enable-libx264 --enable-nonfree --enable-shared --enable-libopus --enable-libmp3lame \
    --enable-libvpx
    make
    make install

## OpenCV
    wget https://github.com/Itseez/opencv/archive/3.0.0-beta.zip
    unzip 3.0.0-beta.zip
    cd opencv-3.0.0-beta
    cmake .
    make
    make install

## Live555
    wget http://www.live555.com/liveMedia/public/live555-latest.tar.gz
    tar xaf live555-latest.tar.gz
    cd live
    ./genMakefiles linux-with-shared-libraries 
    make
    make install

# **Live Media Streamer**
## i2dash
Internal dependency

    git clone https://github.com/ua-i2cat/libi2dash.git
    cd libi2dash
    git checkout i2libdash
    make 
    make lib
    make install-lib

## liveMediaStreamer

    git clone https://github.com/ua-i2cat/livemediastreamer.git
    cd livemediastreamer
    ./autogen.sh
    make
    make install
