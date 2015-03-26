## How to record a video of your desktop

### X11 screen grabing

If you need to make a movie from what happen on your screen, and can not use GUI tools like _Istanbul_, _ffmpeg_ is your friend! It will happily grab OpenGL windows as well.

Here a sample command line to compress with _theora_ (should work on all Linuxes):

    ffmpeg -f x11grab -s xga -r 25 -i :0.0 -vcodec libtheora -b 4000k -an -threads 0 /tmp/out.ogv

 * The _-s_ flag specify the size, _-r_ the framerate. Cf [here](http://www.ffmpeg.org/ffmpeg-doc.html#SEC17) for possible values.

Here a sample command line for _H264_ (requires _ffmpeg_ to be compiled with _libx264_ support):

    ffmpeg -f x11grab -s xga -r 25 -i :0.0 -vcodec libx264 -vpre lossless_fast -an -threads 0 /tmp/out.mp4
    ffmpeg -f x11grab -s 1920x1080 -r 25 -i :0.0 -vcodec libx264 -vpre lossless_fast -an -threads 0 /tmp/out.mp4

 * if Unrecognized option ‘preset’

    `sudo apt-get install x264 libx264-120 libx264-dev libavcodec-extra-53`

 * _libx264_ has several presets available. Get a list (and explanations) [here](http://juliensimon.blogspot.com/2009/01/howto-ffmpeg-x264-presets.html).

### Live streaming
It is possible to use _ffserver_ to stream over the network the X11 display