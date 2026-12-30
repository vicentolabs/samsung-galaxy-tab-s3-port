[English](README.md) | [Español](README.es.md) | [Русский](README.ru.md) | [中文](README.zh.md)

# Cheip OS on my Samsung Galaxy Tab S3

I have Cheip OS 0.6.46 running on my Samsung Galaxy Tab S3 SM-T825 (LTE).
This repository is my work notebook for the port: the summary, the progress log,
the build, the reports, the photos and the folder `devices/samsung-gts3lwifi/`,
which is what I send to the Cheip OS pull request.

- Official repository: https://github.com/cheipstudio-cmyk/cheip-os
- My fork: https://github.com/vicentolabs/cheip-os, branch `port/samsung-gts3lwifi`
- Open pull request: https://github.com/cheipstudio-cmyk/cheip-os/pull/540
- Maintainer: vicentolabs

Every time I publish progress in the pull request I also update
`devices/samsung-gts3lwifi/` in this repository.

## The tablet

| | |
|---|---|
| Model | Samsung Galaxy Tab S3 SM-T820 (Wi-Fi) / SM-T825 (LTE) |
| SoC | Qualcomm Snapdragon 820 (APQ8096 / MSM8996) |
| RAM | 4 GB |
| Screen | 9.7 inch, 2048 x 1536, Super AMOLED |
| GPU | Adreno 530 (freedreno, OpenGL ES 3.1) |
| Kernel | mainline Linux 7.3.1 (`linux-postmarketos-qcom-msm8996` 7.3.1-r33) |
| Base | wh1ter0z3/gts3lwifi-mainline, pinned to commit 2f7425911323c3261133bed6aeacfe368ff5f83a |
| Boot chain | Samsung S-Boot -> lk2nd in `boot` -> kernel -> Cheip OS in `userdata` |
| Service manager | OpenRC |

## What works

Tested on a real SM-T825 with Cheip OS 0.6.46:

- Boot: lk2nd in the `boot` partition, Cheip OS in `userdata`.
- Display at 2048x1536 and 60 Hz.
- GPU on `linuxkms-femtovg` / `skia-opengl`.
- Touch (Synaptics s5807, RMI4) and touch buttons.
- Wi-Fi and Bluetooth (QCA6174).
- Audio playback (ADSP).
- Battery and charging (SM5705).
- Flashlight.
- Waydroid (F-Droid, Aurora; slow first start).

## What is missing

- S Pen, camera, microphone, sensors, rotation, suspend, fingerprint, modem.
- Camera sensors (IMX258, S5K5E3) show up in libcamera but opening one times
  out on the CCI bus.
- Microphone lists ALSA routes but does not record yet.
- Fingerprint reader (Egis ET510) needs stock blobs and TrustZone.

## Progress record

- [`devices/samsung-gts3lwifi/PROGRESS.md`](devices/samsung-gts3lwifi/PROGRESS.md)
- [`devices/samsung-gts3lwifi/device.json`](devices/samsung-gts3lwifi/device.json)
- [`devices/samsung-gts3lwifi/README.md`](devices/samsung-gts3lwifi/README.md)

## Photos

![Home screen](devices/samsung-gts3lwifi/01-home-cheip-os-galaxy-tab-s3.jpg)

Home screen with Aurora Store visible.

![About page](devices/samsung-gts3lwifi/02-about-cheip-os-0.6.46.jpg)

About page, version 0.6.46.

![Lock screen](devices/samsung-gts3lwifi/03-lockscreen-cheip-os.jpg)

Lock screen.

The copies are oriented so the text reads upright. The originals were not touched.

## Install

See [`devices/samsung-gts3lwifi/install.json`](devices/samsung-gts3lwifi/install.json)
and the Install section in the device README. In short:

1. Back up the tablet and flash lk2nd with Odin.
2. From lk2nd fastboot: `fastboot flash boot boot.img` and
   `fastboot flash userdata samsung-gts3lwifi.img`.
3. `fastboot reboot`.

To return to Android, flash the stock firmware for your exact model and CSC
with Odin.
