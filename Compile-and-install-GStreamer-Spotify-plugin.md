# Compile and install GStreamer Spotify plugin

    git clone https://gitlab.freedesktop.org/kingosticks/gst-plugins-rs gst-plugins-rs-spotify-uri
    cd gst-plugins-rs-spotify-uri
    git checkout spotify-uri-handler
    cargo cbuild -p gst-plugin-spotify
    sudo cp ./target/x86_64-unknown-linux-gnu/debug/libgstspotify.so /usr/lib64/gstreamer-1.0/
