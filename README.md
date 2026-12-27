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

### Paso a paso detallado (así lo hice yo)

**Antes de empezar**
1. Carga la tablet arriba del 80% y respalda todo: esto borra la tablet.
2. Confirma el modelo exacto en Ajustes o en la carcasa: debe ser
   **GT-P5210 (santos10wifi)**. No uses archivos de GT-P5200/GT-P5220.
3. En tu PC Windows instala el Samsung USB Driver con la tablet
   desconectada y reinicia la PC.
4. Descarga de las ligas de arriba: LineageOS 14.1 santos10wifi, TWRP
   3.4.0-3 santos10wifi y Odin 3.13.1. De este repo baja
   `Classic360IA-AutoHeadunit-v0.6-GT-P5210.zip`.
5. Copia el ZIP de LineageOS y el ZIP v0.6 a la memoria interna de la
   tablet. Quita la microSD para que no estorbe.

**Instalar TWRP (solo si no lo tienes o no arranca)**
6. Apaga la tablet. Entra a Download Mode: Volumen Abajo + Power, y luego
   Volumen Arriba para continuar.
7. Abre Odin como administrador, conecta la tablet y espera a que salga
   ID:COM / Added.
8. En AP elige el `.tar` de TWRP. Desmarca **Auto Reboot**. Nunca marques
   Re-Partition ni Nand Erase.
9. Start. Cuando diga PASS, desconecta y entra directo a TWRP con
   Volumen Arriba + Power, sin dejar que arranque Android normal.

**Instalar el sistema y mi paquete**
10. En TWRP, si quieres, Backup de Boot/System/Data.
11. Wipe > Advanced Wipe: Dalvik/ART Cache, System, Data y Cache.
    **No** marques Internal Storage, ahí están los ZIP.
12. Install: primero el ZIP de LineageOS 14.1. **Sin GApps.**
13. Sin reiniciar, Install otra vez: `Classic360IA-AutoHeadunit-v0.6`.
    Si el instalador aborta por modelo o SDK, no fuerces nada: tu tablet
    no es la correcta o el sistema no es Android 7.1.2.
14. Reboot System. El primer arranque tarda 3 a 8 minutos; si pasa de
    10, algo quedó mal.
15. Al iniciar debe abrir Open Headunit. Si Android pregunta por el
    lanzador, elige Open Headunit > **Siempre**.

**Conectar Android Auto**
16. En tu teléfono ten Android Auto actualizado y acepta los permisos.
17. Conecta el teléfono a la tablet con cable USB OTG. Acepta en el
    teléfono usar Android Auto con este dispositivo.
18. En Open Headunit deja 720p/30 fps. Si tironea, baja a 480p.
19. Empareja la tablet por Bluetooth con tu estéreo solo para audio
    multimedia, o usa AUX si notas latencia.
20. Prueba en este orden: Maps, música, llamada y micrófono. Si algo
    falla, revisa el FAQ de abajo antes de reinstalar.

**Solo cambiar el boot (opcional)**
21. Si ya tienes mi paquete y solo quieres la animación a pantalla
    completa, flashea en TWRP
    `SOLO-BOOT-AndroidAuto-FULLSCREEN-v3-GT-P5210.zip` sin wipe. Solo
    reemplaza la bootanimation; el logo Samsung inicial se sigue viendo
    antes, eso no se puede quitar con esto.

### FAQ — dudas frecuentes

**¿Esto es Android Automotive oficial?**
No. Es LineageOS limpio y oculto con Open Headunit como única pantalla
de inicio. Se siente como Android Auto completo, pero por debajo sigue
siendo Android 7.1.2.

**¿Funciona sin teléfono?**
No. Android Auto lo procesa tu teléfono: Maps, música, GPS y llamadas.
La tablet solo es pantalla, táctil, micrófono y audio.

**¿Sirve para mi tablet antigua que no es GT-P5210?**
No lo sé, solo lo probé en la mía. Cada modelo ocupa su propio sistema,
recovery y ajustes. No flashees mis ZIP en otro modelo.

**¿Por qué sin GApps ni cuentas?**
Porque con 1 GB de RAM cada servicio en fondo se nota. Sin GApps la
tablet solo hace una cosa: ser pantalla de Android Auto, y fluye mejor.

**¿Puedo instalar Maps o YouTube Music directo en la tablet?**
No de forma útil: piden Android más nuevo y arquitectura ARM. Por eso
van en el teléfono y se proyectan.

**Se ve chico el boot, centrado.**
Flashea el solo-boot v3 sin wipe: va a 1280x800 nativos, pantalla
completa.

**TWRP no arranca.**
Reinstálalo por Odin como en los pasos 6 a 9, entrando directo a TWRP
sin dejar que arranque Android.

**Odin no reconoce la tablet.**
Reinstala el Samsung USB Driver con la tablet desconectada, reinicia la
PC, prueba otro cable de datos y otro puerto USB.

**El instalador aborta por modelo/SDK.**
Es un candado a propósito. O tu tablet no es GT-P5210 o no instalaste
LineageOS 14.1/Android 7.1.2. No lo fuerces.

**Android Auto tironea o se congela.**
Baja Open Headunit a 480p, usa cable OTG corto y de buena calidad, y
cierra apps pesadas en el teléfono. La tablet decodifica video con
1 GB de RAM, tiene límite.

**¿Puedo cargar la tablet y conectar el teléfono a la vez?**
Con el cable OTG simple no: el único puerto microUSB queda ocupado. Las
opciones son Android Auto inalámbrico cargando directo, o un hub OTG con
interruptor Charge/OTG, pero en esta tablet no está confirmado que
cargue y conecte a la vez; cómpralo solo con devolución.

**El audio llega tarde por Bluetooth.**
Usa AUX al estéreo. Bluetooth es cómodo, AUX es inmediato.

**¿Se puede revertir?**
Sí, con tu respaldo de TWRP o reinstalando un sistema compatible con
GT-P5210. Sin respaldo, volver al Android original de Samsung ocupa su
firmware oficial por Odin.

**¿Dónde dejo la tablet en el carro?**
En un soporte rígido arriba del estéreo, sin tapar tu visión, controles
ni salidas de aire. Alimentación 5V con interruptor y nunca dejarla al
sol: el calor mata la batería.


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

### Detailed step by step (how I did it)

**Before you start**
1. Charge the tablet above 80% and back everything up: this wipes it.
2. Confirm the exact model in Settings or on the case: it must be
   **GT-P5210 (santos10wifi)**. Do not use GT-P5200/GT-P5220 files.
3. On your Windows PC install the Samsung USB Driver with the tablet
   unplugged, then restart the PC.
4. Download from the links above: LineageOS 14.1 santos10wifi, TWRP
   3.4.0-3 santos10wifi and Odin 3.13.1. From this repo get
   `Classic360IA-AutoHeadunit-v0.6-GT-P5210.zip`.
5. Copy the LineageOS ZIP and the v0.6 ZIP to the tablet internal
   storage. Remove the microSD so it does not get in the way.

**Install TWRP (only if you do not have it or it does not boot)**
6. Power off. Enter Download Mode: Volume Down + Power, then Volume Up
   to continue.
7. Open Odin as administrator, plug in the tablet and wait for
   ID:COM / Added.
8. In AP pick the TWRP `.tar`. Uncheck **Auto Reboot**. Never check
   Re-Partition or Nand Erase.
9. Start. On PASS, unplug and boot straight into TWRP with Volume Up +
   Power, without letting normal Android start.

**Install the system and my package**
10. In TWRP, optionally back up Boot/System/Data.
11. Wipe > Advanced Wipe: Dalvik/ART Cache, System, Data and Cache.
    Do **not** check Internal Storage, the ZIPs live there.
12. Install: LineageOS 14.1 ZIP first. **No GApps.**
13. Without rebooting, Install again: `Classic360IA-AutoHeadunit-v0.6`.
    If the installer aborts on model or SDK, do not force it: wrong
    tablet or wrong Android version.
14. Reboot System. First boot takes 3 to 8 minutes; over 10 means
    something went wrong.
15. Open Headunit should come up. If Android asks for a launcher, pick
    Open Headunit > **Always**.

**Connect Android Auto**
16. Keep Android Auto updated on your phone and accept its permissions.
17. Connect the phone to the tablet with a USB OTG cable. Accept using
    Android Auto with this device on the phone.
18. In Open Headunit use 720p/30 fps. If it stutters, drop to 480p.
19. Pair the tablet to your stereo over Bluetooth for media audio only,
    or use AUX if you notice latency.
20. Test in this order: Maps, music, call and microphone. If something
    fails, check the FAQ below before reinstalling.

**Boot animation only (optional)**
21. If you already run my package and only want the fullscreen boot
    animation, flash `SOLO-BOOT-AndroidAuto-FULLSCREEN-v3-GT-P5210.zip`
    in TWRP with no wipe. It only replaces the boot animation; the
    initial Samsung logo still shows first, that cannot be removed here.

### FAQ

**Is this official Android Automotive?**
No. It is clean, hidden LineageOS with Open Headunit as the only home
screen. It feels like full Android Auto, but underneath it is still
Android 7.1.2.

**Does it work without a phone?**
No. Your phone runs Android Auto: Maps, music, GPS and calls. The tablet
is only screen, touch, microphone and audio.

**Will it work on my old tablet that is not a GT-P5210?**
I do not know, I only tested mine. Each model needs its own system,
recovery and tweaks. Do not flash my ZIPs on another model.

**Why no GApps or accounts?**
With 1 GB of RAM every background service shows. Without GApps the
tablet does one thing only: be an Android Auto display, and it runs
smoother.

**Can I install Maps or YouTube Music on the tablet itself?**
Not usefully: they need newer Android and ARM. That is why they run on
the phone and get projected.

**The boot animation looks small and centered.**
Flash the boot-only v3 with no wipe: native 1280x800, fullscreen.

**TWRP does not boot.**
Reinstall it with Odin as in steps 6 to 9, booting straight into TWRP
without letting Android start.

**Odin does not see the tablet.**
Reinstall the Samsung USB Driver with the tablet unplugged, restart the
PC, try another data cable and another USB port.

**The installer aborts on model/SDK.**
That is a lock on purpose. Either your tablet is not a GT-P5210 or you
did not install LineageOS 14.1/Android 7.1.2. Do not force it.

**Android Auto stutters or freezes.**
Drop Open Headunit to 480p, use a short good OTG cable, and close heavy
apps on the phone. The tablet decodes video with 1 GB of RAM, it has
limits.

**Can I charge the tablet and connect the phone at the same time?**
Not with a plain OTG cable: the only microUSB port is taken. Options are
wireless Android Auto while charging directly, or a Charge/OTG switch
hub, but charge-plus-OTG is unconfirmed on this tablet; buy only with
returns.

**Bluetooth audio is late.**
Use AUX into the stereo. Bluetooth is convenient, AUX is instant.

**Can I revert?**
Yes, with your TWRP backup or by installing a GT-P5210 compatible system
again. Without a backup, going back to stock Samsung Android needs its
official firmware through Odin.

**Where do I mount the tablet in the car?**
On a rigid mount above the stereo, without blocking your view, controls
or air vents. 5V power with a switch, and never leave it in the sun:
heat kills the battery.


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
