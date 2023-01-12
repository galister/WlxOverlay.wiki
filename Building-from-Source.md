# How to Build

The project uses the standard dotnet build pipeline.

Note: [xshm-cap](https://github.com/galister/xshm-cap) binaries are included, but feel free to build your own!

```
git clone https://github.com/galister/X11Overlay.git
cd X11Overlay
dotnet build
```

Then, run with:

```
cd bin/debug/net6.0
./X11Overlay
```

(Start SteamVR before running this.)