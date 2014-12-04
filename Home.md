Welcome to webrtcbuilds!

# Installation
Grab a prebuilt binary for your platform from [the releases](https://github.com/vsimon/webrtcbuilds/releases) and unzip it.

# Usage Guide
To compile a simple application, you could run the following command:
## Linux
`$ g++ -o test test.c -DWEBRTC_POSIX -I<webrtcbuilds-folder>/include -L<webrtcbuilds-folder>/lib/Release 
-lwebrtc_full $(pkg-config nss --libs) -lpthread -lrt`

and coming soon...

`$ export PKG_CONFIG_PATH=<webrtcbuilds-folder>/lib/Release/pkgconfig`

`$ g++ -o test test.c $(pkg-config --cflags --libs --define-variable=prefix=<webrtcbuilds-folder> libwebrtc_full)`

where \<webrtcbuilds-folder\> is the extracted folder from the installation step.