# Keyboard Config Invalid

This happens when there are keys in the virtual keyboard that are dead on your physical layout.

### Solutions:

##### Option A: Fix the keyboard layout
Open Resources/keyboard.yaml and see the notes on how to do this. Also, feel free to reach out if you need help (Discord link below)

##### Option B: Try using the master branch, which ignores dead keys (you'll need dotnet-sdk-6.0 installed):

```
git clone https://github.com/galister/X11Overlay x11overlay
cd x11overlay
dotnet run
```

# PlatformError: Wayland while using X11

The error message will look like this:

```
Silk.NET.GLFW.GlfwException: GLFW Init failed, PlatformError: Wayland: Failed to connect to display
```

**Solution:**
Your disto should provide separate packages for `glfw-wayland` and `glfw-x11`, which conflict. Simply install the X11 version over the Wayland one. (X11 one will work under XWayland as well).

**On Arch-based distros:**
`pacman -S glfw-x11`

# Discord Server

Hop on to this [Discord Server](https://discord.gg/gHwJ2vwSWV) and poke me if you need more help.