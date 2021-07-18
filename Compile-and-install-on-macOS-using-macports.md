macports does not currently have Qt 6 in their repository, so you need to compile with Qt 5 instead.

First install xcode tools:

    xcode-select --install

Download and install macports from: https://www.macports.org/install.php

Prepare macports:

    port -v selfupdate

Install dependencies through port:

    sudo port -N install glib2 pkgconfig cmake boost protobuf-cpp sqlite3 gnutls chromaprint fftw taglib
    sudo port -N install qt5-qtbase qt5-qttools qt5-sqlite-plugin
    sudo port -N install gstreamer1 gstreamer1-gst-plugins-base gstreamer1-gst-plugins-good gstreamer1-gst-plugins-bad gstreamer1-gst-plugins-ugly gstreamer1-gst-libav
    sudo port -N install libcdio libmtp

Install create-dmg:

    mkdir -p ~/build
    cd ~/build
    git clone https://github.com/create-dmg/create-dmg
    cd create-dmg
    sudo make install

Set environment variables:

    export GIO_EXTRA_MODULES=/opt/local/lib/gio/modules
    export GST_PLUGIN_SCANNER=/opt/local/libexec/gstreamer-1.0/gst-plugin-scanner
    export GST_PLUGIN_PATH=/opt/local/lib/gstreamer-1.0

Get code and prepare build:

    mkdir -p ~/build
    cd ~/build
    git clone https://github.com/strawberrymusicplayer/strawberry
    cd strawberry
    mkdir build
    cd build

(If you already did `git clone`, do `git pull` to make sure you have the latest code).

Compile and create DMG:

    cmake .. -DCMAKE_BUILD_TYPE=Debug -DCMAKE_PREFIX_PATH=/opt/local/lib/cmake -DBUILD_WITH_QT5=ON -DUSE_BUNDLE=ON -DENABLE_SPARKLE=OFF
    make -j$(nproc)
    make install
    make dmg

Install:

To install, either open the DMG, drag Strawberry over to Applications, or manually copy the strawberry.app folder over to /Applications/
