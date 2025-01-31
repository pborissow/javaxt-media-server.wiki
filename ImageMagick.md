ImageMagick is used to extract metadata and create JPEG files for images that the core Java JDK does not support (e.g. HEIC).
Note that output JPEG files are rotated "up". 

The JavaXT Media Server has been developed using ImageMagick version **7.1.1** (Q16-HDRI)

## Ubuntu Installation

Download "magick" here:
- https://imagemagick.org/script/download.php

Example:
```
wget https://imagemagick.org/archive/binaries/magick
```

This will download an AppImage. You can verify the download like this:
```
./magick -version
```

If you run into errors, you might need to install FUSE to run the AppImage. Example:
```
sudo apt install libfuse2
```

## Windows Installation

Simply download and run the Windows installer. Installers are found here:
- https://imagemagick.org/script/download.php#windows


