[English](README.md) | [Español](README.es.md) | [Русский](README.ru.md) | [中文](README.zh.md)

# Cheip OS na moem Samsung Galaxy Tab S3

U menya Cheip OS 0.6.46 rabotaet na Samsung Galaxy Tab S3 SM-T825 (LTE).
Etot repositorij - rabochij bloknot porta: rezume, zhurnal progressa,
sborka, otchety, fotografii i papka `devices/samsung-gts3lwifi/`, kotoruyu
ya otpravlyayu v pull request Cheip OS.

- Oficialnyj repositorij: https://github.com/cheipstudio-cmyk/cheip-os
- Moj fork: https://github.com/vicentolabs/cheip-os, vetka `port/samsung-gts3lwifi`
- Otkrytyj pull request: https://github.com/cheipstudio-cmyk/cheip-os/pull/540
- Maintainer: vicentolabs

Kazhdyj raz, kogda ya publikuyu progress v pull request, ya obnovlyayu
`devices/samsung-gts3lwifi/` v etom repositorii.

## Planshet

| | |
|---|---|
| Model | Samsung Galaxy Tab S3 SM-T820 (Wi-Fi) / SM-T825 (LTE) |
| SoC | Qualcomm Snapdragon 820 (APQ8096 / MSM8996) |
| RAM | 4 GB |
| Ekran | 9,7 djujma, 2048 x 1536, Super AMOLED |
| GPU | Adreno 530 (freedreno, OpenGL ES 3.1) |
| Kernel | mainline Linux 7.3.1 (`linux-postmarketos-qcom-msm8996` 7.3.1-r33) |
| Baza | wh1ter0z3/gts3lwifi-mainline, zafiksirovano na commit 2f7425911323c3261133bed6aeacfe368ff5f83a |
| Tsep zagruzki | Samsung S-Boot -> lk2nd v `boot` -> kernel -> Cheip OS v `userdata` |
| Menedzher servisov | OpenRC |

## Chto rabotaet

Provereno na realnom SM-T825 s Cheip OS 0.6.46:

- Zagruzka: lk2nd v razdele `boot`, Cheip OS v `userdata`.
- Ekran 2048x1536 pri 60 Hz.
- GPU na `linuxkms-femtovg` / `skia-opengl`.
- Sensornyj vvod (Synaptics s5807, RMI4) i sensornye knopki.
- Wi-Fi i Bluetooth (QCA6174).
- Vosproizvedenie zvuka (ADSP).
- Batareya i zaryadka (SM5705).
- Fonarik.
- Waydroid (F-Droid, Aurora; pervyj start medlennyj).

## Chto otsutstvuet

- S Pen, kamera, mikrofon, datchiki, povorot, zhdushij rezhim, opechatok, modem.
- Sensory kamery (IMX258, S5K5E3) vidny v libcamera, no otkrytie odnoj zavisae
  na shine CCI.
- Mikrofon perechislyaet marshruty ALSA, no esche ne zapisyvaet.
- Skaner opechatkov (Egis ET510) trebuet stock-blobov i TrustZone.

## Zhurnal progressa

- [`devices/samsung-gts3lwifi/PROGRESS.md`](devices/samsung-gts3lwifi/PROGRESS.md)
- [`devices/samsung-gts3lwifi/device.json`](devices/samsung-gts3lwifi/device.json)
- [`devices/samsung-gts3lwifi/README.md`](devices/samsung-gts3lwifi/README.md)

## Fotografii

![Domashnij ekran](devices/samsung-gts3lwifi/01-home-cheip-os-galaxy-tab-s3.jpg)

Domashnij ekran s vidimym Aurora Store.

![Stranica O programme](devices/samsung-gts3lwifi/02-about-cheip-os-0.6.46.jpg)

Stranica O programme, versiya 0.6.46.

![Ekran blokirovki](devices/samsung-gts3lwifi/03-lockscreen-cheip-os.jpg)

Ekran blokirovki.

Kopii povyornuty tak, chtoby tekst chitalsya pryamo. Originaly ne trogali.

## Ustanovka

Sm. [`devices/samsung-gts3lwifi/install.json`](devices/samsung-gts3lwifi/install.json)
i razdel Install v README ustroystva. Vkratce:

1. Sdelat rezervnuyu kopiyu i proshit lk2nd cherez Odin.
2. Iz fastboot lk2nd: `fastboot flash boot boot.img` i
   `fastboot flash userdata samsung-gts3lwifi.img`.
3. `fastboot reboot`.

Chtoby vernutsya v Android, proshyjte tochnyj stock firmware vashej modeli i CSC
cherez Odin.
