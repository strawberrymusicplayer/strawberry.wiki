# Compile and install on MacOs

Strawberry currently compiles and runs on MacOs, but the performance is horrible. Also I'm not familiar with making a dmg installer, so there is currently no installer.

First install brew package manager:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Install all dependencies through brew:

`brew install glib pkgconfig cmake boost protobuf protobuf-c qt`

`brew install sqlite --with-fts`

`brew install gstreamer gst-plugins-base`

`brew install gst-plugins-good --with-flac`

`brew install gst-plugins-bad gst-plugins-ugly`

`brew install chromaprint`

`export Qt5_DIR=/usr/local/opt/qt5/lib/cmake`

`export GST_SCANNER_PATH=/usr/local/Cellar/gstreamer/1.14.4/libexec/gstreamer-1.0/gst-plugin-scanner`

`export GST_PLUGIN_PATH=/usr/local/lib/gstreamer-1.0`

`git clone https://github.com/jonaski/strawberry`

`cd strawberry`

`mkdir build`

`cd build`

`cmake ..`

`make -j8`

`make install`

The binary should be in ./strawberry.app/Contents/MacOs/
