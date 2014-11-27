In order to deploy and use liveMediaStreamer, it is necessary to use Live Media Streamer WebGUI  [[https://github.com/ua-i2cat/liveMediaStreamerWebGUI]].

Moreover, UDP kernel buffers MUST be modified in order to support high bit rate data (for example Full HD video).

    sysctl -w net.core.rmem_max=2097152 (2^21)
    sysctl -w net.core.wmem_max=2097152 (2^21)
    sysctl -w net.core.wmem_default=2097152 (2^21)
