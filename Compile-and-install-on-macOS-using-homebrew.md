Strawberry currently compiles and runs on macOS

First install xcode tools and brew package manager:

    xcode-select --install
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Install all dependencies through brew:

    brew install glib pkgconfig cmake boost protobuf protobuf-c qt6 chromaprint sqlite gnutls fftw taglib
    brew install gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-libav
    brew install libcdio libmtp create-dmg

Set environment variables (Intel x86_64):

    export GIO_EXTRA_MODULES=/usr/local/lib/gio/modules
    export GST_PLUGIN_SCANNER=/usr/local/opt/gstreamer/libexec/gstreamer-1.0/gst-plugin-scanner
    export GST_PLUGIN_PATH=/usr/local/lib/gstreamer-1.0

Set environment variables (Apple Silicon):

    export GIO_EXTRA_MODULES=/opt/homebrew/lib/gio/modules
    export GST_PLUGIN_SCANNER=/opt/homebrew/opt/gstreamer/libexec/gstreamer-1.0/gst-plugin-scanner
    export GST_PLUGIN_PATH=/opt/homebrew/lib/gstreamer-1.0

Prepare build:

    mkdir -p ~/build
    cd ~/build
    git clone https://github.com/strawberrymusicplayer/strawberry
    cd strawberry
    mkdir build
    cd build

(If you already did `git clone`, do `git pull` to make sure you have the latest code).

Configure build (Intel x86_64):

    cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/usr/local/opt/qt6/lib/cmake -DBUILD_WITH_QT6=ON -DUSE_BUNDLE=ON -DENABLE_SPARKLE=OFF

Configure build (Apple Silicon):

    cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/opt/homebrew/opt/qt6/lib/cmake -DBUILD_WITH_QT6=ON -DUSE_BUNDLE=ON -DENABLE_SPARKLE=OFF

Build:

    make -j$(nproc)
    make install

Remove problematic plugins:

    sudo rm -rf /usr/local/opt/qt6/share/qt/plugins/virtualkeyboard /usr/local/opt/qt6/share/qt/plugins/platforminputcontexts

Manually copy libbrotlicommon.1.dylib, this file isn't copied by macdeployqt:

    mkdir -p strawberry.app/Contents/Frameworks/
    cp /usr/local/lib/libbrotlicommon.1.dylib strawberry.app/Contents/Frameworks/

Create DMG:

    make dmg

You might get errors i make deploy about missing gstreamer plugins because homebrew does not have all gstreamer plugins, you need to edit `3rdparty/macdeployqt/shared.cpp` and remove the the specific files from the `gstreamer_plugins` list.

Install:

To install, either open the DMG, drag Strawberry over to Applications, or manually copy the strawberry.app folder over to /Applications/
