# Prerequisites

- Varjo Quad Views is **incompatible** with OpenXR Toolkit. You must disable OpenXR Toolkit first.

# Configuration file

## Locations

In order of look-up:

1) `%LocalAppData%\Varjo-Foveated/settings.cfg` (you must create this folder and the file yourself, or copy from the fallback path below)

2) `%ProgramFiles%\OpenXR-Varjo-Foveated\settings.cfg`

First file that is found is used!

## Syntax

```
peripheral_multiplier=1
focus_multiplier=1
no_eye_tracking=0
turbo_mode=1
```

- `peripheral_multiplier` is the resolution multiplier for the peripheral region. This is a decimal number. It is a multipler of **dimensions** not number of pixels. For example, if the resolution configured in Varjo Base is 2000x1500, a multiplier of 2 will give 4000x3000 (each dimension multiplied by 2).
- `focus_multiplier` is the resolution multiplier for the focus (fovea) region. This is a decimal number. It is a multipler of **dimensions** not number of pixels.
- `no_eye_tracking` is a value 0 or 1, where 1 disables the use of the eye tracker.
- `turbo_mode` is a value 0 or 1, where 1 enables [Turbo Mode](https://mbucchia.github.io/OpenXR-Toolkit/other-features.html#turbo-mode), a signature feature from [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/).

# Log file

**Location:** `%LocalAppData%\Varjo-Foveated\varjo-foveated.log`

Things you want to look for:

```
Requested extension: XR_VARJO_quad_views
```

This means your application is indeed requesting the use of Varjo quad views, which makes Foveated Rendering possible.

```
supportsFoveatedRendering = 1
```

This means you eye tracker is properly configured.

```
Trying to locate configuration file at 'C:\Users\mbucchia\AppData\Local\Varjo-Foveated\settings.cfg'...
  Found option 'peripheral_multiplier=1'
  Found option 'focus_multiplier=1'
  Found option 'turbo_mode=1'
  Found option 'no_eye_tracking=0'
```

A recap of where your config is loaded from, and which values are being picked up.

```
Peripheral resolution: 1096x940 (multiplier: 0.500)
Focus resolution 3600x3600 (multiplier: 3.000)
```

These are the resolutions you are **requesting**. The game is free to use them... or ignore them. DCS seems to accept any value.

```
Creating swapchain with resolution: 1096x940
Creating swapchain with resolution: 3600x3600
```

These are the resolutions you are actually getting. With DCS, this normally matches the values you have requested above.