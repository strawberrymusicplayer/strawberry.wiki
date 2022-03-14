## Compile dependencies

This will take several hours to complete.

    mkdir "$HOME/build"
    cd "$HOME/build"
    git clone https://github.com/strawberrymusicplayer/strawberry-macos-dependencies
    cd strawberry-macos-dependencies
    make -j$(nproc)


## Compile strawberry

    PATH="$HOME/build/strawberry-macos-dependencies/usr/bin:/opt/local/bin:$PATH" \
    MACOSX_DEPLOYMENT_TARGET=10.15 \
    CFLAGS="-I$HOME/build/strawberry-macos-dependencies/usr/include" \
    CXXFLAGS="-I$HOME/build/strawberry-macos-dependencies/usr/include" \
    LDFLAGS="-L$HOME/build/strawberry-macos-dependencies/usr/lib -Wl,-rpath,$HOME/build/strawberry-macos-dependencies/usr/lib" \
    PKG_CONFIG_EXECUTABLE="$HOME/build/strawberry-macos-dependencies/usr/bin/pkg-config" \
    PKG_CONFIG_PATH="$HOME/build/strawberry-macos-dependencies/usr/lib/pkgconfig" \
    cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_PREFIX_PATH="$HOME/build/strawberry-macos-dependencies/usr/lib/cmake" \
        -DBUILD_WITH_QT6=ON \
        -DBUILD_WERROR=OFF \
        -DUSE_BUNDLE=ON \
        -DBoost_INCLUDE_DIR="$HOME/build/strawberry-macos-dependencies/usr/include" \
        -DProtobuf_INCLUDE_DIR="$HOME/build/strawberry-macos-dependencies/usr/include" \
        -DProtobuf_LIBRARY="$HOME/build/strawberry-macos-dependencies/usr/lib/libprotobuf.dylib" \
        -DProtobuf_PROTOC_EXECUTABLE="$HOME/build/strawberry-macos-dependencies/usr/bin/protoc" \
        -DFFTW3_DIR="$HOME/build/strawberry-macos-dependencies/usr"

    cmake --build . --parallel

    cmake --install .


### Fix macdeployqt and macdeploycheck

    install_name_tool -change "@rpath/QtCore.framework/Versions/A/QtCore" "$HOME/build/strawberry-macos-dependencies/usr/lib/QtCore.framework/Versions/A/QtCore" "$HOME/build/strawberry/build/3rdparty/macdeployqt/macdeployqt"
    install_name_tool -change "@rpath/QtCore.framework/Versions/A/QtCore" "$HOME/build/strawberry-macos-dependencies/usr/lib/QtCore.framework/Versions/A/QtCore" "$HOME/build/strawberry/build/ext/macdeploycheck/macdeploycheck"


### Copy additional files

    mkdir -p strawberry.app/Contents/PlugIns/gstreamer
    cp "$HOME/build/strawberry-macos-dependencies/usr/lib/libsoup-2.4.1.dylib" strawberry.app/Contents/PlugIns/gstreamer


## Set environment variables

    export GIO_EXTRA_MODULES="$HOME/build/strawberry-macos-dependencies/usr/lib/gio/modules"
    export GST_PLUGIN_SCANNER="$HOME/build/strawberry-macos-dependencies/usr/libexec/gstreamer-1.0/gst-plugin-scanner"
    export GST_PLUGIN_PATH="$HOME/build/strawberry-macos-dependencies/usr/lib/gstreamer-1.0"

## Deploy

    make deploy

## Create dmg

    make dmg
