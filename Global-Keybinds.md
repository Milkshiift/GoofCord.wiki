# Global Keybinds

This feature allows setting keybind shortcuts that work even when GoofCord is not focused.

# How to Set a Keybind

1. Open Discord settings
2. Navigate to the **Keybinds** tab
3. Select an action and record your desired keybind

If you run into problems, see [Platform Compatibility](#platform-compatibility) and [known issues](https://github.com/Milkshiift/GoofCord/issues/184).

# Platform Compatibility

## Windows
Should work out of the box, except for the problems listed in the [known issues](https://github.com/Milkshiift/GoofCord/issues/184).

## Linux

### Wayland
Global keybinds are only fully supported if your environment supports the **XDG Global Keybinds Portal** (KDE Plasma, GNOME).

**If your compositor does not support the portal**, you can manually trigger keybinds using command-line arguments:

1. Open DevTools with `Ctrl+Shift+I` and go to the **Console** tab
2. Set a keybind as described in [How to Set a Keybind](#how-to-set-a-keybind)
3. An array of objects will appear in the console — find your keybind and note its **id**
4. Launch GoofCord with `--keybind-down="<ID>"` and `--keybind-up="<ID>"` to trigger it. The former emulates a key press, the latter emulates a key release inside Discord.
5. Bind these commands in your compositor's shortcut settings

This flow will hopefully be improved in the future.    
**Note:** "Toggle ..." actions activate on key release, so both `--keybind-down` and `--keybind-up` must be passed in succession.

### X11
Should work out of the box, except for the problems listed in the [known issues](https://github.com/Milkshiift/GoofCord/issues/184).

## macOS
Currently unsupported. Tracking issue: https://github.com/tuxinal/venbind/issues/6

# Internal Architecture

When a global keybind is triggered, the following happens:
```
Key press -> OS / Compositor -> Venbind -> GoofCord emulates key press inside Discord -> Discord executes action
```