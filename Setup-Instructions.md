# Requirements when using with the X Window System

The following libraries are required when running on X11:
- libX11.so
- libXtst.so
- libxcb.so
- libxcb-xfixes.so
- libxcb-randr.so
- libxcb-shm.so
- libxcb-xinerama.so
- [xshm-cap](https://github.com/galister/xshm-cap) (compiled .so is included, but you can also build it from source)

On Arch Linux:
```
pacman -S libx11 libxcb libxtst xorg-xmodmap
```

# Requirements when using with Wayland

Your Wayland compositor needs to implement the following protocols:
- One of: `zwlr_screencopy_v1`, `zwlr_export_dmabuf_v1` (dmabuf WIP)
- `zwp_virtual_keyboard_v1`
- `zwlr_virtual_pointer_v1`
- `zxdg_output_v1`

#### Compositors known to work:
- mir-based compositors
- wlroots-based compositors

# How to Run

1. Uncompress anywhere
2. Always start SteamVR first!
3. Run `./X11Overlay`

Working directory should be the folder where the X11Overlay executable is located.

## Trouble?

See the [README](https://github.com/galister/X11Overlay/blob/master/README.md#known-issues) for known issues and their workarounds!

# Customization Options

## SteamVR Bindings

X11Overlay ships with bindings for Index and Oculus controllers. If you do have a different controller and need help with bindings, feel free to reach out.

**Extra bindings can be found [here](https://github.com/galister/X11Overlay/tree/bindings)!**

Instructions to create your own bindings:
- `Click`: keyboard typing and clicking on the screen. set this to your triggers.
- `Grip`: for moving overlays. 
  - Recommended: `Grip` input with pressure mode, pressure 70%. Release pressure 50%
- `Pose`: set this to the controller tip, if you have that option.
- `Scroll`: set this to your joystick, and choose smooth mode
- `ShowHide`: Show/hide the current layout.
  - Recommended: DoubleClick on B / Y on your non-dominant hand
- `AltClick`: push-to-talk or arbitrary shell execute, optional. `config.yaml` to configure.
- `ClickModifierRight`: bind this to a capacitive touch action, if able
- `ClickModifierMiddle`: bind this also to a capacitive touch action
  - `ClickModifierRight` takes precedence, so this can be a button that you may accidentally touch while reaching for `ClickModifierRight`

If you can't bind the modifiers due to lack of buttons, see the `config.yaml` for alternatives.

If you're left handed, set `primary_hand: Left` in `config.yaml`.

### Creating your own Binding

On Linux, the SteamVR bindings screen will freeze on you most of the time. 
##### If you have access to Windows
Do your binding on Windows, then choose `Export Bindings to File` and save that as `actions_binding_{controller-type}.json` in the X11Overlay folder. Then, add this json as a default binding for your controller type on the bottom of `actions.json`.

##### If you do not have access to Windows
Try getting an `actions_binding_xxx.json` file for your controller from another game and modify that for X11Overlay.

If you do end up making bindings for a controller type that's not yet supported, please make a pull request or send me your json file some other way.

## Custom Keyboard

The default layout is my personal 60% layout, reflecting my real life setup. The layout can be changed via the `Resources/keyboard.yaml` file.

If you do end up making a layout, please submit it with a pull request, in order to so save others the trouble.

## Other Configuration

See the `Resources/config.yaml` for additional config options.

# Building from Source

The project uses the standard dotnet build pipeline.

In addition to the dependencies above, you'll also need the dotnet-6.0 SDK installed.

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