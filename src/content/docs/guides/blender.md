---
title: Blender
description: "Run Blender on the iPhone's or iPad's GPU in an Ubuntu VM: what it needs, installing it, and switching its viewport to Vulkan."
---

Blender's viewport can draw on the iPhone's or iPad's GPU, through the VM's
Vulkan. It isn't in the images, since it adds about 590 MB to a VM's disk, but
it installs with one command and remembers its settings.

## What it needs

- **crate 0.2 or later**, on an iPhone or iPad with Metal 4: an A14 or M1 chip,
  or later.
- **KosmicKrisp**, the Vulkan driver in **Settings › Graphics › Vulkan driver**.
  It's the default. MoltenVK, the other choice, lacks what Blender's Vulkan
  needs.
- **An Ubuntu VM** whose Mesa is 26.2 or later, with **Vulkan on the GPU** on
  in its settings (the default for Ubuntu). Check the Mesa version in the VM's
  terminal:

  ```sh
  dpkg-query -W mesa-vulkan-drivers
  ```

  If it's older, or not installed, see
  [An Ubuntu VM with an older Mesa](#an-ubuntu-vm-with-an-older-mesa).
- **Memory:** Blender's Material Preview takes about 2 GB more than the idle
  desktop. Give the VM 6 GB or more in its settings.

Arch Linux ARM has no Blender package, and Debian 13's Mesa is too old for
Vulkan on the GPU, so it starts with that off.

## Install it

In the VM's terminal:

```sh
sudo apt install blender
```

It downloads about 180 MB. Blender then appears among the VM's apps.

## Switch the viewport to Vulkan

Blender starts on OpenGL, which it can only get on the CPU in the VM (it needs
OpenGL 4.3), so it's slow until it uses Vulkan:

1. Open **Edit › Preferences › System**.
2. Set **Backend** to **Vulkan**.
3. Quit Blender and open it again. It remembers the setting.

To try it once without changing the setting, start it from the terminal:

```sh
blender --gpu-backend vulkan
```

On an iPad Pro (M4), the default scene redraws in about 18 ms in Solid view and
23 ms in Material Preview, and orbiting follows your finger at the display's
rate.

## Turn off Continuous Grab

For now, also open **Edit › Preferences › Input**, and under **Mouse** turn
off **Continuous Grab**. With it on, orbiting, panning or moving something by
dragging jumps around: Blender keeps moving the pointer back while you drag,
which the VM's pointer can't follow yet. A later crate update won't need this.

## An Ubuntu VM with an older Mesa

Ubuntu 26.04 itself still has Mesa 26.0, whose GPU Vulkan can't draw to a
window: Blender would start on it and fail to show anything. The images take
Mesa 26.2 from Ubuntu's `resolute-proposed`, with the libdrm it needs and
nothing else. To do the same in a VM
installed before that:

```sh
echo "deb http://ports.ubuntu.com/ubuntu-ports resolute-proposed main restricted universe" \
  | sudo tee /etc/apt/sources.list.d/resolute-proposed.list
printf 'Package: *\nPin: release a=resolute-proposed\nPin-Priority: 100\n\nPackage: src:mesa src:libdrm\nPin: release a=resolute-proposed\nPin-Priority: 990\n' \
  | sudo tee /etc/apt/preferences.d/mesa-proposed
sudo apt update
sudo apt install mesa-vulkan-drivers
sudo apt upgrade
```

Only Mesa and the libdrm it needs come from `resolute-proposed`; everything
else stays on Ubuntu's release.

## If it's slow or doesn't start

- Check **Settings › Graphics** in crate shows **KosmicKrisp**, and the VM's
  settings have **Vulkan on the GPU** on. A change to either applies the next
  time crate opens or the VM starts.
- If Blender won't start after switching to Vulkan, start it with
  `blender --gpu-backend opengl` and set the backend back.
- [Export the logs](/crate/guides/logs/) and
  [open an issue](https://github.com/oneamendez/crate-ios/issues).
