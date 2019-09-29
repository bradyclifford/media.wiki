# Overview

# HTPC
* Ombi

# Video 
## Video Editing
### Media Clean-up
Trim video without transcoding
* [Lossless Cut](https://github.com/mifi/lossless-cut)

### Media Editors
* [Davinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve/)

## Video Conversions
* https://handbrake.fr/
* https://vidcoder.net/

### ffmpeg
#### Car Video Conversion
```
ffmpeg -i input.m4v -vf scale=720:-1 -vcodec mpeg4 -acodec aac -b:v 4M -maxrate 4M -bufsize 1M -b:a 128k -pass 2 output.mp4
```
/bradyclifford/media/blob/master/convert/car.bat

## Video Muxers
* [tsMuxeR](https://www.videohelp.com/software/tsMuxeR)

# Audio Editing
* [Audacity](https://sourceforge.net/projects/audacity/)

# Optical Media

## Rip Media
* [DVD Flick](http://www.dvdflick.net/)

## Burn Media
* Burn Video Files to [Optical Media](https://www.howtogeek.com/310705/how-to-burn-any-video-file-to-a-playable-blu-ray-disc/)
* Author: [DVD Flick](http://www.dvdflick.net/download.php)
* DVDShrink

# Meta Handling
* [Media Center Master](mediacentermaster.com)

# Video Screensavers
* https://sourceforge.net/projects/videosaver
* https://www.reddit.com/r/VideoPaper/