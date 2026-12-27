# Classic360IA AutoHeadunit for old Samsung Tab3-10.1" — GT-P5210

## Español

Este proyecto sirve para darle una **segunda vida a nuestras viejas
tablets** y convertirlas en **pantallas full Android Auto** tipo kiosco,
en mi caso para mi Chevy C2 2008. El teléfono procesa Maps, música y
llamadas; la tablet es pantalla, táctil, micrófono y audio.

**Ojo:** solo lo he probado en la tablet que estuvimos haciendo yo y la IA,
mi Samsung Galaxy Tab 3 10.1 GT-P5210. No sé si funciona en las demás
tablets Android antiguas; cada modelo ocupa su propio sistema, recovery
y ajustes, y puede que ni arranque.

**Probado y utilizado en la tablet Samsung Galaxy Tab 3 10.1 Wi-Fi
GT-P5210 (santos10wifi)**, pantalla **TFT LCD de 10.1 pulgadas,
1280x800 (WXGA), 149 ppi**, Intel Atom x86 y 1 GB RAM. No es teoría: lo instalé y arrancó correctamente en mi tablet el 26 dic 2026.

**Autoría:** proyecto realizado por mí junto con **IA**: yo definí el
objetivo, probé e instalé en mi tablet; IA creó y optimizó el paquete
Classic360IA AutoHeadunit y la bootanimation.

### Contenido
- `releases/Classic360IA-AutoHeadunit-v0.6-GT-P5210.zip` — paquete TWRP optimizado
  para 1 GB RAM: receptor Android Auto como HOME único, debloat, sin
  animaciones, Bluetooth al arrancar, bootanimation Android Auto.
- `releases/SOLO-BOOT-AndroidAuto-FULLSCREEN-v3-GT-P5210.zip` — solo cambia
  la bootanimation a pantalla completa 1280x800, sin wipe.
- `releases/` — solo mi última versión v0.6 y el paquete solo-boot v3.
- `bootanimation/` y `previews/` — mis bootanimations y sus vistas previas.
- `docs/` — guía de instalación y plan de optimización.

### Referencias externas necesarias para instalar
Este repositorio **no incluye** el sistema base ni el recovery. Se ocupan,
descargados de sus fuentes:
- **LineageOS 14.1 no oficial santos10wifi** (Android 7.1.2, sin GApps) —
  build comunitaria para GT-P5210: https://androidfilehost.com/?fid=8889791610682909910
- **TWRP 3.4.0-3 santos10wifi** — recovery: https://androidfilehost.com/?fid=8889791610682909883 ; por Odin
  si no arranca (sin Auto Reboot, sin Re-Partition).
- **Open Headunit** — receptor Android Auto de código abierto incluido en
  el paquete como app de sistema/HOME:
  https://github.com/andre-rinas/open-headunit
- **Odin 3.13.1** (https://odindownload.com/) y **Samsung USB Driver**
  oficial (https://developer.samsung.com/android-usb-driver) para
  flashear TWRP desde PC Windows.
- Teléfono Android con Android Auto, cable USB OTG y estéreo con
  Bluetooth/AUX.

### Instalación resumida
1. TWRP > Wipe Dalvik/System/Data/Cache (no Internal Storage).
2. Instalar LineageOS 14.1 santos10wifi sin GApps.
3. Sin reiniciar, instalar Classic360IA AutoHeadunit v0.6.
4. Reiniciar; HOME = Open Headunit > Siempre.
5. Android Auto a 720p/30 fps; si tironea, 480p.

---

## English

This project gives our **old tablets a second life** by turning them into
**full Android Auto kiosk displays**, in my case for my 2008 Chevy C2.
The phone runs Maps, music and calls; the tablet is the screen, touch
input, microphone and audio out.

**Heads up:** I have only tested this on the tablet IA and I built it on,
my Samsung Galaxy Tab 3 10.1 GT-P5210. I do not know if it works on other
old Android tablets; each model needs its own system, recovery and
tweaks, and it may not even boot.

**Tested and used on the Samsung Galaxy Tab 3 10.1 Wi-Fi GT-P5210
(santos10wifi)** tablet, **10.1-inch TFT LCD display, 1280x800 (WXGA),
149 ppi**, Intel Atom x86 and 1 GB RAM. Not theory: I installed it and it booted correctly on my tablet on
Dec 26, 2026.

**Authorship:** project made by me together with **IA**: I defined the
goal, tested and installed it on my tablet; IA built and optimized the
Classic360IA AutoHeadunit package and the boot animation.

### Contents
- `releases/Classic360IA-AutoHeadunit-v0.6-GT-P5210.zip` — TWRP package optimized
  for 1 GB RAM: Android Auto receiver as the only HOME, debloat, no
  animations, Bluetooth on boot, Android Auto boot animation.
- `releases/SOLO-BOOT-AndroidAuto-FULLSCREEN-v3-GT-P5210.zip` — only
  replaces the boot animation with a fullscreen 1280x800 one, no wipe.
- `releases/` — only my latest version v0.6 and the boot-only v3 package.
- `bootanimation/` and `previews/` — my boot animations and their previews.
- `docs/` — install guide and optimization plan (Spanish).

### External references required to install
This repository does **not** include the base system or recovery. You need,
from their own sources:
- **Unofficial LineageOS 14.1 santos10wifi** (Android 7.1.2, no GApps) —
  community build for GT-P5210: https://androidfilehost.com/?fid=8889791610682909910
- **TWRP 3.4.0-3 santos10wifi** — recovery: https://androidfilehost.com/?fid=8889791610682909883 ; flash with
  Odin if it does not boot (no Auto Reboot, no Re-Partition).
- **Open Headunit** — open-source Android Auto receiver, bundled in the
  package as system app/HOME:
  https://github.com/andre-rinas/open-headunit
- **Odin 3.13.1** (https://odindownload.com/) and the official
  **Samsung USB Driver** (https://developer.samsung.com/android-usb-driver)
  to flash TWRP from a Windows PC.
- An Android phone with Android Auto, a USB OTG cable and a car stereo
  with Bluetooth/AUX.

### Quick install
1. TWRP > Wipe Dalvik/System/Data/Cache (not Internal Storage).
2. Flash LineageOS 14.1 santos10wifi without GApps.
3. Without rebooting, flash Classic360IA AutoHeadunit v0.6.
4. Reboot; set HOME = Open Headunit > Always.
5. Android Auto at 720p/30 fps; drop to 480p if it stutters.

---

## Agradecimientos

Gracias a quienes hicieron posible que yo armara esto con IA:

- **LineageOS** y la comunidad que mantuvo la build 14.1 para santos10wifi
  en AndroidFileHost; de ahí saqué el sistema base.
- **Team Win (TWRP)** y quien compiló TWRP 3.4.0-3 para santos10wifi; de
  ahí me guié para flashear e instalar.
- **andre-rinas / Open Headunit**
  (https://github.com/andre-rinas/open-headunit); su receptor Android Auto
  es el corazón de mi pantalla.

## Acknowledgements

Thanks to everyone who made it possible for me to build this with IA:

- **LineageOS** and the community behind the 14.1 santos10wifi build on
  AndroidFileHost; that is where I got the base system.
- **Team Win (TWRP)** and whoever built TWRP 3.4.0-3 for santos10wifi;
  that guided my flashing and install steps.
- **andre-rinas / Open Headunit**
  (https://github.com/andre-rinas/open-headunit); its Android Auto
  receiver is the heart of my display.
