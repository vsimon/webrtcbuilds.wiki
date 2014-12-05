# Installation
Grab a prebuilt binary for your platform from [the releases](https://github.com/vsimon/webrtcbuilds/releases) and unzip it.

# Usage Guide
To compile a simple application, run the following command:
## Linux
`$ export PKG_CONFIG_PATH=<webrtcbuilds-folder>/lib/Release/pkgconfig`

`$ g++ -o test test.cpp $(pkg-config --cflags --libs --define-variable=prefix=<webrtcbuilds-folder> libwebrtc_full)`

where \<webrtcbuilds-folder\> is the extracted folder from the installation step.