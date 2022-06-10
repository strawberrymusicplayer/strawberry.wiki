
    git clone https://gitlab.freedesktop.org/kingosticks/gst-plugins-rs
    cd gst-plugins-rs
    git checkout spotify-uri-handler
    cargo cbuild -p gst-plugin-spotify
    sudo cp ./target/x86_64-unknown-linux-gnu/debug/libgstspotify.so /usr/lib64/gstreamer-1.0/
