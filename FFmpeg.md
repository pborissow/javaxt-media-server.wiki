The JavaXT Media Server uses FFmpeg to extract metadata, generate images, and create mp4 copies of video files. FFmpeg is not bundled with the Media Server and is installed separately. Once installed, you can configure the Media Server to use FFmpeg by specifying a path in the admin panel.

Note that FFmpeg is 100% optional. You don't need it to run the Media Server. However, without it you cannot index video files.

## FFmpeg Version
The JavaXT Media Server has been developed and tested with FFmpeg version **4.3.1**

## Ubuntu Installation
```
sudo snap install ffmpeg
ffmpeg -version
```

## Windows Installation
Download static binaries. Example: ffmpeg-4.3.1-win64-static.zip
- https://www.videohelp.com/software/ffmpeg/old-versions