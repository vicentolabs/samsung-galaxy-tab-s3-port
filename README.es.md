[English](README.md) | [Español](README.es.md) | [Русский](README.ru.md) | [中文](README.zh.md)

# Cheip OS en mi Samsung Galaxy Tab S3

Tengo Cheip OS 0.6.46 funcionando en mi Samsung Galaxy Tab S3 SM-T825 (LTE).
Este repositorio es el cuaderno de trabajo del port: el resumen, el registro de
progreso, la compilacion, los informes, las fotos y la carpeta
`devices/samsung-gts3lwifi/`, que es lo que mando a la pull request de Cheip OS.

- Repo oficial: https://github.com/cheipstudio-cmyk/cheip-os
- Mi fork: https://github.com/vicentolabs/cheip-os, rama `port/samsung-gts3lwifi`
- Pull request abierta: https://github.com/cheipstudio-cmyk/cheip-os/pull/540
- Mantenedor: vicentolabs

Cada vez que publico un avance en la pull request actualizo tambien
`devices/samsung-gts3lwifi/` en este repositorio.

## La tablet

| | |
|---|---|
| Modelo | Samsung Galaxy Tab S3 SM-T820 (Wi-Fi) / SM-T825 (LTE) |
| SoC | Qualcomm Snapdragon 820 (APQ8096 / MSM8996) |
| RAM | 4 GB |
| Pantalla | 9,7 pulgadas, 2048 x 1536, Super AMOLED |
| GPU | Adreno 530 (freedreno, OpenGL ES 3.1) |
| Kernel | mainline Linux 7.3.1 (`linux-postmarketos-qcom-msm8996` 7.3.1-r33) |
| Base | wh1ter0z3/gts3lwifi-mainline, fijado al commit 2f7425911323c3261133bed6aeacfe368ff5f83a |
| Cadena de arranque | Samsung S-Boot -> lk2nd en `boot` -> kernel -> Cheip OS en `userdata` |
| Gestor de servicios | OpenRC |

## Lo que funciona

Probado en un SM-T825 real con Cheip OS 0.6.46:

- Arranque: lk2nd en la particion `boot`, Cheip OS en `userdata`.
- Pantalla a 2048x1536 y 60 Hz.
- GPU en `linuxkms-femtovg` / `skia-opengl`.
- Tactil (Synaptics s5807, RMI4) y botones tactiles.
- Wi-Fi y Bluetooth (QCA6174).
- Reproduccion de audio (ADSP).
- Bateria y carga (SM5705).
- Linterna.
- Waydroid (F-Droid, Aurora; primer inicio lento).

## Lo que falta

- S Pen, camara, microfono, sensores, rotacion, suspension, huella, modem.
- Los sensores de camara (IMX258, S5K5E3) aparecen en libcamera pero abrir uno
  se agota en el bus CCI.
- El microfono lista rutas ALSA pero todavia no graba.
- El lector de huellas (Egis ET510) necesita blobs stock y TrustZone.

## Registro de progreso

- [`devices/samsung-gts3lwifi/PROGRESS.md`](devices/samsung-gts3lwifi/PROGRESS.md)
- [`devices/samsung-gts3lwifi/device.json`](devices/samsung-gts3lwifi/device.json)
- [`devices/samsung-gts3lwifi/README.md`](devices/samsung-gts3lwifi/README.md)

## Fotos

![Pantalla de inicio](devices/samsung-gts3lwifi/01-home-cheip-os-galaxy-tab-s3.jpg)

Pantalla de inicio con Aurora Store visible.

![Pagina Acerca de](devices/samsung-gts3lwifi/02-about-cheip-os-0.6.46.jpg)

Pagina Acerca de, version 0.6.46.

![Pantalla de bloqueo](devices/samsung-gts3lwifi/03-lockscreen-cheip-os.jpg)

Pantalla de bloqueo.

Las copias estan giradas para que el texto se lea derecho. Los originales no se
tocaron.

## Instalar

Ver [`devices/samsung-gts3lwifi/install.json`](devices/samsung-gts3lwifi/install.json)
y la seccion Install del README del dispositivo. En resumen:

1. Respaldar la tablet y flashear lk2nd con Odin.
2. Desde el fastboot de lk2nd: `fastboot flash boot boot.img` y
   `fastboot flash userdata samsung-gts3lwifi.img`.
3. `fastboot reboot`.

Para volver a Android, flashear el firmware stock exacto de tu modelo y CSC con
Odin.
