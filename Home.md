# MyRtspClient
"MyRtspClient" is a RTSP client based on JRTPLIB. It is aimed at high performance on embeded system. Although, Live555 is good enough to make every thing in order, it takes too much CPU occupation for embeded system. That is why "MyRtspClient" is born.

## Compiling
Prerequisite:
* c++ compiler
* cmake

Compiling options are in files _myRtspClient/config.<platform>_, such as _config.linux_, which specify the compiling tools and their flags. Here is an example for platform of x86/x64 linux.

`$ cd myRtspClient/`

`$ ./genMakefiles linux`

`$ make`

## Usage of examples
There are 3 example programs in _myRtspClient/example/_: simple_example, complete_example, common_example.
Here is a usage example, which '_rtsp://192.168.81.145/ansersion_' is thr RTSP URI:

`$ ./common_example rtsp://192.168.81.145/ansersion`

Then the program will get h264 data and write them into file '_test_packet_recv.h264_'. Then you could use _ffplay_ to play it.

