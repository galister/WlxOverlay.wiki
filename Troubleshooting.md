# Lasers are not visible

I have heard of a single case when no matter what we've tried the lasers wouldn't show.

If you run into this, try enabling the `fallback_cursors` option in the `config.yaml`. 

Also please reach out as I want to know more about this issue. (Discord link below)

# PlatformError: Wayland while using X11

The error message will look like this:

```
Silk.NET.GLFW.GlfwException: GLFW Init failed, PlatformError: Wayland: Failed to connect to display
```

**Solution:**
Your distro should provide separate packages for `glfw-wayland` and `glfw-x11`, which conflict. Simply install the X11 version over the Wayland one. (X11 one will work under XWayland as well).

**On Arch-based distros:**
`pacman -S glfw-x11`

# Discord Server

Hop on to this [Discord Server](https://discord.gg/gHwJ2vwSWV) and poke me if you need more help.