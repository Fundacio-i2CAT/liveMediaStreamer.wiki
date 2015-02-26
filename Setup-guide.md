# **Environment**

The environment requirements to correctly install and deploy liveMediaStreamer.
* Ubuntu 14.04 x64
* g++4.8 compiler
* It is highly recommended to uninstall _apt_ versions of:
    * libavutil, libavformat, libavcodec, libavfilter, libavdevice, libswscale, libavresample
    * liblivemedia-dev

NOTE: default (and recommended) installation path is _/usr/local/_

# **Third-party libraries**
Download the [i2CAT_dependencies](http://uadevsrv.i2cat.net:8083/job/i2CAT_dependencies/ws/i2CAT_dependencies.tar.bz) and untar to _/usr/local_.

**liveMediaStreamer**
Let's say you untared _i2CAT_dependencies_ to _/home/user/i2CAT_dependencies_

    git clone https://github.com/ua-i2cat/livemediastreamer.git
    cd livemediastreamer
    ./autogen.sh  --with-livemedia=/home/user/i2CAT_dependencies/ --with-ffmpeg=/home/user/i2CAT_dependencies/
    LD_LIBRARY_PATH=/home/user/i2CAT_dependencies/lib make
    sudo make install

You can now follow up with the [[Deployment-guide|Deployment-guide]]