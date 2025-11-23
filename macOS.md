# macOS support
On macOS, the mod does **not work out of the box**. To enable video playback, you must manually install GStreamer through Homebrew.

## Installing GStreamer

Run the following command in Terminal:

```
brew install gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly
```

This will install the full GStreamer stack required for media handling.

#### If Homebrew is not installed

If you don’t have Homebrew yet, install it with:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, run the command printed by the installer to add Homebrew to your PATH, then run the GStreamer installation command above again.
