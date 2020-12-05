
# Compile and install on linux

    git clone https://github.com/strawberrymusicplayer/strawberry
    mkdir build
    cd build
    cmake ../strawberry
    make -j$(nproc)
    sudo make install