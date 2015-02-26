# **Environment**

The environment requirements to correctly install and deploy liveMediaStreamer.
* Ubuntu 14.04 x64
* g++4.8 compiler
* It is highly recommended to uninstall _apt_ versions of:
    * libavutil, libavformat, libavcodec, libavfilter, libavdevice, libswscale, libavresample
    * liblivemedia-dev

NOTE: default (and recommended) installation path is _/usr/local/_

# **Third-party libraries**
Download the [i2CAT_dependencies.tar.bz](http://uadevsrv.i2cat.net:8083/job/i2CAT_dependencies/ws/i2CAT_dependencies.tar.bz) and untar to _/usr/local_. Use [i2CAT_dependencies.md5](http://uadevsrv.i2cat.net:8083/job/i2CAT_dependencies/ws/i2CAT_dependencies.md5) to check file integrity.

    E.g. tar xf i2CAT_dependencies.tar.bz -C /usr/local/
# **liveMediaStreamer**

    git clone https://github.com/ua-i2cat/livemediastreamer.git
    cd livemediastreamer
    ./autogen.sh
    make
    sudo make install

You can now follow up with the [[Deployment-guide|Deployment-guide]]