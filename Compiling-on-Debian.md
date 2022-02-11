Dependencies:

Install required dependencies:

    apt-get install -y \
    git make cmake gcc g++ gettext \
    libboost-dev libglib2.0-dev dpkg-dev libdbus-1-dev libprotobuf-dev protobuf-compiler libsqlite3-dev libgnutls28-dev \
    libasound2-dev libpulse-dev \
    qtbase5-dev qtbase5-private-dev qtbase5-dev-tools qttools5-dev libqt5x11extras5-dev \
    libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-alsa gstreamer1.0-pulseaudio \
    libchromaprint-dev libfftw3-dev libtag1-dev \
    libcdio-dev libmtp-dev libgpod-dev libimobiledevice-dev libplist-dev libusbmuxd-dev

Compile:

    git clone https://github.com/strawberrymusicplayer/strawberry
    cd strawberry
    mkdir build
    cd build
    cmake ..
    make -j$(nproc)
    sudo make install

(If you already did `git clone`, do `git pull` to make sure you have the latest code).