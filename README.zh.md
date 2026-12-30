[English](README.md) | [Español](README.es.md) | [Русский](README.ru.md) | [中文](README.zh.md)

# Cheip OS zai wo de Samsung Galaxy Tab S3 shang

Wo zai Samsung Galaxy Tab S3 SM-T825 (LTE) shang pao tong le Cheip OS 0.6.46.
Ben cang ku shi port de gong zuo bi ji: zong jie, jin du ji lu, bian yi, bao
gao, zhao pian yi ji `devices/samsung-gts3lwifi/` wen jian jia, wo ba ta men
fa dao Cheip OS de pull request.

- Guan fang cang ku: https://github.com/cheipstudio-cmyk/cheip-os
- Wo de fork: https://github.com/vicentolabs/cheip-os, fen zhi `port/samsung-gts3lwifi`
- Yi kai fang de pull request: https://github.com/cheipstudio-cmyk/cheip-os/pull/540
- Maintainer: vicentolabs

Mei ci zai pull request zhong fa bu jin du, wo ye hui geng xin ben cang ku zhong
de `devices/samsung-gts3lwifi/`.

## Ping ban

| | |
|---|---|
| Xing hao | Samsung Galaxy Tab S3 SM-T820 (Wi-Fi) / SM-T825 (LTE) |
| SoC | Qualcomm Snapdragon 820 (APQ8096 / MSM8996) |
| RAM | 4 GB |
| Ping mu | 9.7 cun, 2048 x 1536, Super AMOLED |
| GPU | Adreno 530 (freedreno, OpenGL ES 3.1) |
| Kernel | mainline Linux 7.3.1 (`linux-postmarketos-qcom-msm8996` 7.3.1-r33) |
| Ji chu | wh1ter0z3/gts3lwifi-mainline, gu ding dao commit 2f7425911323c3261133bed6aeacfe368ff5f83a |
| Qi dong lian | Samsung S-Boot -> lk2nd zai `boot` -> kernel -> Cheip OS zai `userdata` |
| Fu wu guan li | OpenRC |

## Yi zheng chang gong zuo de

Zai zhen shi SM-T825 shang yi Cheip OS 0.6.46 ce shi guo:

- Qi dong: `boot` fen qu li de lk2nd, Cheip OS zai `userdata`.
- Ping mu 2048x1536, 60 Hz.
- GPU shi yong `linuxkms-femtovg` / `skia-opengl`.
- Chu mo (Synaptics s5807, RMI4) he chu mo an jian.
- Wi-Fi he Bluetooth (QCA6174).
- Yin pin bo fang (ADSP).
- Dian chi he chong dian (SM5705).
- Shou dian tong.
- Waydroid (F-Droid, Aurora; shou ci qi dong jiao man).

## Hai que shao de

- S Pen, xiang ji, mai ke feng, chuan gan qi, xuan zhuan, xuan fu, zhi wen, dian xin.
- Xiang ji chuan gan qi (IMX258, S5K5E3) hui zai libcamera li chu xian, dan da kai yi ge shi hui zai CCI zong xian shang chao shi.
- Mai ke feng neng lie chu ALSA lu you, dan hai bu neng lu yin.
- Zhi wen du qi (Egis ET510) xu yao stock blob he TrustZone.

## Jin du ji lu

- [`devices/samsung-gts3lwifi/PROGRESS.md`](devices/samsung-gts3lwifi/PROGRESS.md)
- [`devices/samsung-gts3lwifi/device.json`](devices/samsung-gts3lwifi/device.json)
- [`devices/samsung-gts3lwifi/README.md`](devices/samsung-gts3lwifi/README.md)

## Zhao pian

![Zhu ping mu](devices/samsung-gts3lwifi/01-home-cheip-os-galaxy-tab-s3.jpg)

Zhu ping mu, ke jian Aurora Store.

![Guan yu ye mian](devices/samsung-gts3lwifi/02-about-cheip-os-0.6.46.jpg)

Guan yu ye mian, ban ben 0.6.46.

![Suo ping](devices/samsung-gts3lwifi/03-lockscreen-cheip-os.jpg)

Suo ping.

Fu ben yi jing fan zheng, wen zi ke yi zheng chang yue du. Yuan wen jian mei you dong.

## An zhuang

Kan [`devices/samsung-gts3lwifi/install.json`](devices/samsung-gts3lwifi/install.json)
he she bei README li de Install bu fen. Jian yao:

1. Bei fen ping ban, ran hou yong Odin shua ru lk2nd.
2. cong lk2nd fastboot: `fastboot flash boot boot.img` he
   `fastboot flash userdata samsung-gts3lwifi.img`.
3. `fastboot reboot`.

Yao hui dao Android, yong Odin shua ru ni de xing hao he CSC de zhun que stock
firmware.
