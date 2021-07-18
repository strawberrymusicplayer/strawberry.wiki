Dependencies:

Install required dependencies:

    pacman -S --noconfirm git make cmake gcc pkgconf gettext udisks2 dbus sqlite3 alsa-lib pulseaudio boost protobuf gnutls \
    qt5-base qt5-x11extras qt5-tools gst-plugins-base gst-plugins-good vlc phonon-qt5 taglib chromaprint \
    libcdio libmtp libgpod libusbmuxd libplist libimobiledevice

Compile:

    git clone https://github.com/strawberrymusicplayer/strawberry
    cd strawberry
    mkdir build
    cd build
    cmake ..
    make -j$(nproc)
    sudo make install

(If you already did `git clone`, do `git pull` to make sure you have the latest code).
