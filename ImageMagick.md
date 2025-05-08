The JavaXT Media Server uses ImageMagick to extract metadata and read images that the core Java JDK does not support (e.g. HEIC). ImageMagick is not bundled with the Media Server and is installed separately. Once installed, you can configure the Media Server to use ImageMagick by specifying a path in the admin panel.

Note that ImageMagick is 100% optional. You don't need it to run the Media Server. However, without it you may not be able to index certain images (e.g. HEIC).

## ImageMagick Version
The JavaXT Media Server has been tested using ImageMagick version **7.1.1** (Q16-HDRI)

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
