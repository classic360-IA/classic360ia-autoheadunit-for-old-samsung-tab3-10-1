# Classic360IA AutoHeadunit v0.1 — GT-P5210
Paquete kiosco sobre LineageOS 14.1 (Android 7.1.2), sin GApps.
Uso único: Google Maps + música + teléfono/micrófono desde el teléfono vía Android Auto.
Audio al estéreo del Chevy C2 2008 por Bluetooth (AUX como respaldo).
Estado: prototipo creado y verificado en estructura/scripts. NO probado aún en la tablet.

SHA-256 del ZIP: 9cb64177c1e9b3b710be25cb393cc26910c5590b05a6fc45187522b4792e7b9b
Open Headunit incluido: v4.2.2, APK oficial de GitHub, SHA-256 verificado contra el release.

## Qué hace
- Open Headunit como app de sistema y HOME único; arranque directo en Android Auto.
- Debloat de apps no esenciales; sin cuentas ni servicios de Google en la tablet.
- Animaciones a 0, pantalla horizontal fija, despierta mientras carga, sin bloqueo.
- Permisos de micrófono/ubicación concedidos; Bluetooth encendido al arrancar.
- Bootanimation Classic360IA AutoHeadunit.
- El instalador verifica modelo santos10wifi y SDK 25; si no coincide, aborta.

## Orden de instalación (cuando yo apruebe flashear)
1. Respaldo completo en TWRP (boot, system, data) y copiarlo a PC.
2. Batería >80%, quitar microSD durante el proceso.
3. Instalar TWRP santos10wifi con Odin (PC Windows, cable de datos).
4. Instalar LineageOS 14.1 santos10wifi SIN GApps. Primer arranque y Wi-Fi.
5. Reiniciar a TWRP e instalar Classic360IA-AutoHeadunit-v0.1-GT-P5210.zip.
6. Primer arranque: si pide app de inicio, elegir Open Headunit / Car Launcher, Siempre.
7. En Open Headunit: resolución 720p, 30 fps, H.264 hardware. Si hay tirones, 480p.
8. Emparejar tablet -> estéreo por Bluetooth, solo audio multimedia. Probar llamada y micrófono.
9. Conectar teléfono: USB OTG primero (más estable); Wi-Fi después si se quiere cargar la tablet a la vez.

## Límites honestos
- Maps/YouTube Music/llamadas corren en el teléfono; sin teléfono no hay Android Auto.
- 1 GB RAM: puede haber lag; la prueba real manda.
- Bluetooth A2DP tiene latencia; si molesta en llamadas, AUX.
- Reversible restaurando el respaldo TWRP.
