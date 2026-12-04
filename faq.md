---
title: FAQ
permalink: /faq/
layout: default
---

### What's the deal with Windows images?

While modern Linux distributions use partition schemes and filesystems that are
compatible with both USB drives and optical media at the same time, Windows ISOs
only work on DVDs.

This is because they use the UDF filesystem, which most BIOSes don't support on
USB drives.

In order to make Windows ISOs work with EtchDroid they must first be converted
to a different filesystem.

### Why is it no longer possible to write Apple DMG images?

Writing DMG images is a very uncommon use case and maintaining support for them
is a lot of work. I've decided to remove support for them in order to focus on
stability and performance.

### Why does Android say the USB drive has issues after using EtchDroid?

The short answer is that Android doesn't support the filesystem types used by
most operating system ISOs. You can safely ignore the warning and keep going.

There's a [separate page]({{ site.baseurl }}/broken_usb/) with further
explanations and instructions on how to format the USB drive once you're done
using it.

### Why can't I use the internal SD card slot?

Unfortunately, Android does not allow apps to write to the internal SD card
slot in the way that is required in order to write disk images.

Only USB devices can ever be supported.

Other apps might be able to get around this limitation by using root access;
EtchDroid does not require root and will never do so.

### How do I flash a Raspberry Pi Pico?

EtchDroid 2.3 and later can flash UF2 firmware to boards with an RP2040 or
RP2350 chip, like the Raspberry Pi Pico and Pico 2:

1. Hold the board's BOOTSEL button while you plug it in, then let go.
2. Open the `.uf2` file in EtchDroid and pick the board, which shows up as
   "Raspberry Pi RP2 Boot" or "Raspberry Pi RP2350 Boot".
3. Tap "Flash firmware". The board restarts with the new firmware after a few
   seconds.

Make sure the file is for your chip: a board ignores firmware made for the other
one, and EtchDroid tells you when it didn't restart.

### My issue is not listed here

You can <a href="{{ site.github }}/discussions" target="_blank" rel="noopener">ask the community on GitHub</a>.
