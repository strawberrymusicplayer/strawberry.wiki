Strawberry currently compiles and runs on macOS

First install xcode tools and brew package manager:

    xcode-select --install
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Install all dependencies through brew:

    brew install glib pkgconfig cmake boost protobuf protobuf-c qt6 chromaprint sqlite gnutls fftw
    brew install gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-libav
    brew install libcdio libmtp create-dmg

Install sparkle:

    brew install --cask sparkle
    sudo ln -s /usr/local/Caskroom/sparkle/$(ls /usr/local/Caskroom/sparkle | head -n1) /usr/local/opt/sparkle

Set environment variables (Intel x86_64):

    export Qt6_DIR=/usr/local/opt/qt6/lib/cmake
    export Qt6LinguistTools_DIR=/usr/local/opt/qt6/lib/cmake/Qt6LinguistTools
    export GIO_EXTRA_MODULES=/usr/local/lib/gio/modules
    export GST_PLUGIN_SCANNER=/usr/local/opt/gstreamer/libexec/gstreamer-1.0/gst-plugin-scanner
    export GST_PLUGIN_PATH=/usr/local/lib/gstreamer-1.0

Set environment variables (Apple Silicon):

    export Qt6_DIR=/opt/homebrew/opt/qt6/lib/cmake
    export Qt6LinguistTools_DIR=/opt/homebrew/opt/qt6/lib/cmake/Qt6LinguistTools
    export GIO_EXTRA_MODULES=/opt/homebrew/lib/gio/modules
    export GST_PLUGIN_SCANNER=/opt/homebrew/opt/gstreamer/libexec/gstreamer-1.0/gst-plugin-scanner
    export GST_PLUGIN_PATH=/opt/homebrew/lib/gstreamer-1.0

Get code, compile and create DMG:

    git clone https://github.com/strawberrymusicplayer/strawberry`
    cd strawberry
    mkdir build
    cd build
    cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_WITH_QT6=ON -DUSE_BUNDLE=ON
    make -j$(nproc)
    make install
    make dmg

Install:

To install, either open the DMG, drag Strawberry over to Applications, or manually copy the strawberry.app folder over to /Applications/
