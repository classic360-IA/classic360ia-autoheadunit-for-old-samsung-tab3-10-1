# Instalación directa: LineageOS 14.1 + Classic360IA AutoHeadunit v0.1
Equipo: Samsung Galaxy Tab 3 10.1 Wi-Fi GT-P5210 (santos10wifi)
Mi decisión: 24 dic 2026, instalación directa.

## Archivos exactos
1. TWRP inicial Odin: twrp-3.0.2-0-santos10wifi.tar.md5
   - Hilo TWRP GT-P52XX en XDA, variante Wi-Fi GT-P5210.
   - NO usar santos103g ni santos10lte.
2. TWRP actualizado: twrp-3.4.0-3-santos10wifi.img (10 MB)
   - https://androidfilehost.com/?fid=8889791610682909883
   - MD5: 81f5a4156a6a84d7308bb30a3a1d1d29
3. LineageOS: lineage-14.1-20200808-UNOFFICIAL-santos10wifi.zip (336.5 MB)
   - https://androidfilehost.com/?fid=8889791610682909910
   - MD5: d45cb9bbdad561e39ce3fe365abfec38
   - SIN GApps.
4. Classic360IA-AutoHeadunit-v0.1-GT-P5210.zip
   - SHA-256: 9cb64177c1e9b3b710be25cb393cc26910c5590b05a6fc45187522b4792e7b9b
5. Odin 3.13.1 en PC Windows + drivers Samsung + cable USB de datos.

## Antes de tocar nada
- Batería >80%.
- Quitar microSD durante todo el proceso (causa fallos TWRP en este modelo).
- Copiar a memoria interna: TWRP 3.4 img, LineageOS zip, Classic360IA AutoHeadunit zip.
- Aceptar borrado total de la tablet.
- Respaldo de fotos/archivos a PC antes.

## Paso 1: TWRP por Odin
1. Apagar. Download Mode: Volumen Abajo + Power, luego Volumen Arriba.
2. Odin como administrador, conectar cable, esperar ID:COM / Added.
3. AP/PDA: twrp-3.0.2-0-santos10wifi.tar.md5
4. Desmarcar Auto Reboot. NO marcar Re-Partition ni Nand Erase.
5. Start. Al terminar PASS, entrar directo a recovery: Volumen Arriba + Power.
   Si arranca Android normal, el recovery de fábrica restaura el suyo: repetir.

## Paso 2: respaldo y TWRP 3.4
1. En TWRP: Backup boot+system+data. Copiar respaldo a PC si se puede.
2. Install > Install Image > twrp-3.4.0-3-santos10wifi.img > Recovery.
3. Reboot > Recovery.

## Paso 3: LineageOS + Classic360IA AutoHeadunit
1. Wipe > Advanced: Dalvik, System, Data, Cache. NO Internal Storage.
2. Install lineage-14.1-20200808-UNOFFICIAL-santos10wifi.zip
3. Sin reiniciar, Install Classic360IA-AutoHeadunit-v0.1-GT-P5210.zip
4. Reboot System. Primer arranque tarda varios minutos.
5. Si pide app de inicio: Open Headunit / Car Launcher > Siempre.
6. Wi-Fi de la tablet solo para hora/ajustes; sin cuentas Google.

## Paso 4: Android Auto + Bluetooth estéreo
1. Emparejar tablet -> estéreo Chevy por Bluetooth, solo audio multimedia.
2. Open Headunit: 720p, 30 fps. Si hay tirones, 480p.
3. Conectar teléfono por USB OTG primero; probar Maps, YouTube Music, llamada y micrófono.
4. Wi-Fi inalámbrico después, solo si USB funciona bien.
5. Si Bluetooth da latencia en llamadas: AUX.

## Si algo falla
- No arranca: volver a TWRP y restaurar respaldo.
- Error de modelo/SDK en Classic360IA AutoHeadunit: no forzar, reportar texto exacto.
- Pantalla negra tras TWRP 3.4: reflashear TWRP 3.0.2 por Odin y quedarse en esa versión.
