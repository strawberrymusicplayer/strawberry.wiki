Dependencies:

Install required dependencies:

    pacman -S --noconfirm git make cmake gcc pkgconf gettext udisks2 dbus sqlite3 alsa-lib pulseaudio boost protobuf gnutls fftw \
    qt6-base qt6-tools gst-plugins-base gst-plugins-good taglib chromaprint \
    libcdio libmtp libgpod

Compile:

    git clone https://github.com/strawberrymusicplayer/strawberry
    cd strawberry
    mkdir build
    cd build
    cmake ..
    make -j$(nproc)
    sudo make install

(If you already did `git clone`, do `git pull` to make sure you have the latest code).
