# NVIDIA + Hyprland Notes

This document captures field notes from validating this repo on an Arch-based host with proprietary NVIDIA drivers and a Hyprland primary desktop.

## Hyprland Input Isolation

For Hyprland hosts, do not apply KDE-style `ID_INPUT` stripping to newer `ydotoold` virtual devices (`0x2333:0x6666`). On wlroots-based setups that can hide the devices from the headless Sway session too, which leaves Moonlight mouse and keyboard input non-functional.

The working Hyprland model is:

- leave the repo's Hyprland udev rule as a no-op placeholder
- disable Sunshine passthrough devices in Hyprland config instead
- keep the headless Sway config responsible for accepting the virtual devices it needs

The relevant repo changes for this are already present in:

- `install.sh`
- `udev/85-sunshine-input-isolation-kde.rules`
- `sway-sunshine/config`

## NVIDIA Encoder Behavior

This repo's default model is a wlroots headless backend:

- `WLR_BACKENDS=headless,libinput`
- Sunshine `capture = wlr`

That model still works for many setups, but on at least one validated proprietary NVIDIA system it hit a real limitation:

- Sunshine discovered NVENC successfully
- a stream using the headless `wlr` capture path still fell back away from the intended fast path
- higher-bitrate behavior was materially worse than a DRM-backed KMS session on the same machine

In the same environment, a separate remote-only Sway session on a real DRM/KMS output with Sunshine `capture = kms` and `encoder = nvenc` did initialize NVENC cleanly and support the target ultrawide mode.

## Practical Takeaway

If you are using this repo on NVIDIA and observe one or more of the following:

- unstable behavior only at higher bitrates
- poor performance compared with expected NVENC results
- `wlr` capture path working functionally but feeling materially worse than expected

then the likely issue is not necessarily Moonlight or raw LAN throughput. It may be a limitation of the wlroots headless capture path on your NVIDIA stack.

## Suggested Fallback Architecture

If the default repo architecture is not sufficient on your NVIDIA host, the next architecture to test is:

1. stop the main desktop session
2. boot or switch into a remote-only terminal session
3. start a DRM-backed Sway session on a dedicated output or virtual EDID display
4. run Sunshine in that session with:
   - `capture = kms`
   - `encoder = nvenc`

That approach is outside the scope of this repo's current install flow, but it is the most promising escalation path if you need stronger NVIDIA performance than the wlroots headless model can deliver on your machine.
