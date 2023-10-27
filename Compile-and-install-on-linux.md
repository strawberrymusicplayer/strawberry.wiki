    git clone --recursive https://github.com/strawberrymusicplayer/strawberry
    mkdir build
    cd build
    cmake ../strawberry
    make -j$(nproc)
    sudo make install

(If you already did `git clone`, do `git pull` to make sure you have the latest code).