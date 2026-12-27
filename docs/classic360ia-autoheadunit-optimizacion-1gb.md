# Classic360IA AutoHeadunit — optimización 1 GB RAM
Dispositivo: Samsung Galaxy Tab 3 10.1 Wi-Fi GT-P5210 (santos10wifi, Intel Atom x86, 1 GB RAM)
Uso único: Google Maps + música (YouTube Music u otro reproductor) + teléfono/micrófono, en Chevy C2 2008.

## Decisión clave
No instalar Google Maps ni YouTube Music actuales dentro de la tablet:
- Google Maps pide Android 9+ para actualizaciones; la tablet llega a Android 7.1.2 con LineageOS 14.1.
- YouTube Music actual pide Android 8/9+ y builds ARM64; la tablet es x86 32-bit.
- GApps en esta tablet la vuelve prácticamente inutilizable.

Ruta fluida: el teléfono corre Android Auto (Maps, YouTube Music, llamadas, datos, GPS del teléfono).
La tablet solo recibe y decodifica la pantalla con Open Headunit / Headunit Reloaded.
Sin servicios de Google en la tablet.

## ROM base
- LineageOS 14.1 no oficial santos10wifi, sin GApps.
- Solo receptor Android Auto como HOME único.
- Ajustes ocultos con acceso de servicio; sin launcher, navegador, galería, correo ni tienda visibles.

## Optimización 1 GB
1. Debloat total: quitar/deshabilitar apps y servicios no esenciales; sin sincronización ni cuentas en la tablet.
2. ro.config.low_ram=true y perfil de memoria conservador; límite de procesos en segundo plano.
3. Animaciones a 0, fondo negro estático, sin efectos ni widgets.
4. Android Auto a 720p máximo, 30 fps, H.264 por hardware; bajar a 480p si hay tirones.
5. ZRAM/swap solo si la prueba muestra cierres por memoria; medir antes de tocar LMK.
6. Pantalla horizontal fija, inmersiva, sin bloqueo, despierta mientras carga.
7. Wi-Fi/Bluetooth solo para el enlace con el teléfono y audio; nada más en segundo plano.
8. Arranque directo al receptor; auto-reconexión USB primero, Wi-Fi como alternativa.

## Teléfono y micrófono
- La GT-P5210 no tiene SIM ni red celular: no marca sola.
- Llamadas salen del teléfono por Android Auto; micrófono y bocinas de la tablet o salida al estéreo.
- Audio al Chevy: AUX si existe; si no, Bluetooth del estéreo o transmisor FM.

## Prueba antes de flashear/comprar soporte
1. Probar receptor en la tablet tal como está, 720p/30 fps.
2. Medir: tiempo de conexión, tirones en Maps, audio, micrófono en llamada, calor y batería.
3. Si pasa: instalar LineageOS + paquete kiosco Classic360IA AutoHeadunit.
4. Si no pasa: bajar a 480p; si aun así falla, no gastar en soporte ni instalación fija.

## Pendiente mío
- ¿El estéreo del Chevy tiene AUX o Bluetooth?
- ¿PC Windows + cable de datos y acepta borrado total de la tablet?
