git clone https://github.com/jonaski/strawberry

mkdir build

cd build

cmake ../strawberry -DCMAKE_PREFIX_PATH=/usr/local/lib/qt5/cmake

make -j8

sudo make install

