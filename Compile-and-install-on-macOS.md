# Compile and install on macOs

Strawberry currently compiles and runs on macOS

First install brew package manager:

`xcode-select --install`

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Install all dependencies through brew:

`brew install glib pkgconfig cmake boost protobuf protobuf-c qt chromaprint`

`brew install sqlite --with-fts`

`brew install gstreamer gst-plugins-base`

`brew install gst-plugins-good --with-flac`

`brew install gst-plugins-bad gst-plugins-ugly`

`brew install libcdio libmtp libimobiledevice libplist`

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

Then manually copy the strawberry.app folder over to /Applications/

