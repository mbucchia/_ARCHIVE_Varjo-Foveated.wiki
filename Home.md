Welcome to the Varjo-Foveated wiki!

# Prerequisites

- Varjo Quad Views is **incompatible** with OpenXR Toolkit. You must disable OpenXR Toolkit first.

# Configuration file

## Locations

In order of look-up:

1) `%LocalAppData%\XR_APILAYER_MBUCCHIA_varjo_foveated.cfg`

2) `%ProgramFiles%\OpenXR-Varjo-Foveated\XR_APILAYER_MBUCCHIA_varjo_foveated.cfg`

First file that is found is used!

## Syntax

```
peripheral_multiplier=0.5
focus_multiplier=1
no_eye_tracking=0
turbo_mode=1
```

- `peripheral_multiplier` is the resolution multiplier for the peripheral region. This is a decimal number. It is a multipler of **dimensions** not number of pixels. For example, if the resolution configured in Varjo Base is 2000x1500, a multiplier of 2 will give 4000x3000 (each dimension multiplied by 2).
- `focus_multiplier` is the resolution multiplier for the focus (fovea) region. This is a decimal number. It is a multipler of **dimensions** not number of pixels.
- `no_eye_tracking` is a value 0 or 1, where 1 disables the use of the eye tracker.
- `turbo_mode` is a value 0 or 1, where 1 enables [Turbo Mode](https://mbucchia.github.io/OpenXR-Toolkit/other-features.html#turbo-mode), a signature feature from [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/).

# Log file

**Location:** `%LocalAppData%\XR_APILAYER_MBUCCHIA_varjo_foveated.log`

Things you want to look for:

```
supportsFoveatedRendering = 1
```

This means you eye tracker is properly configured.

```
Peripheral resolution: 1096x940 (multiplier: 0.500)
Focus resolution 3600x3600 (multiplier: 3.000)
```

These are the resolutions you are **requesting**.

```
Creating swapchain with resolution: 1096x940
Creating swapchain with resolution: 3600x3600
```

These are the resolutions you are actually getting.