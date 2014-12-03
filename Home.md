Welcome to webrtcbuilds!

# Installation
Grab a prebuilt binary for your platform from [the releases](https://github.com/vsimon/webrtcbuilds/releases) and unzip it.

# Usage Guide

## Linux

```
g++ <source-file.cpp> -DWEBRTC_POSIX -I<webrtcbuilds-folder>/include -L<webrtcbuilds-folder>/lib/Release 
-lwebrtc_full $(pkg-config nss --libs) -lpthread -lrt
```
where \<source-file.cpp\> is the application's source code file(s) and \<webrtcbuilds-folder\> is the extracted folder from the installation step.