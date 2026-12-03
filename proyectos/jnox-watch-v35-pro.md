# JNOX Watch V3.5 Pro

*Reloj inteligente redondo a color · mando central del ecosistema JNOX · carcasa y estuche impresos en PETG*

![JNOX Watch V3.5 Pro en la muñeca](../assets/img/jnox-watch-v35-pro.jpg)

Mi reloj de uso diario. Lo construí sobre una placa de desarrollo comercial con pantalla redonda táctil para validar funciones rápido, sin esperar una PCB nueva, y le porté el firmware del [JNOX Watch V3](jnox-watch-v3.md), que después amplié mucho. Además de reloj, es el **mando** de otros aparatos JNOX y de mis proyectos de la universidad: el [Gripper J](gripper-j.md) y el [seguidor solar](seguidor-solar.md).

## Del diseño a la realidad

![Carcasa del V3.5 Pro: modelo 3D y reloj en la muñeca](../assets/img/jnox-watch-v35-pro-3d-vs-real.jpg)
![Estuche «Alas»: modelo 3D e impreso](../assets/img/jnox-watch-v35-pro-estuche-3d-vs-real.jpg)

## Ficha

| | |
|---|---|
| Base | Placa de desarrollo ESP32-S3 (16 MB) con pantalla redonda táctil de 1,28" (240×240) e IMU |
| Ampliación | Micrófono I2S, amplificador de audio, vibrador y GPS, cableados al conector de expansión |
| Carcasa | Diseñada en Autodesk Inventor, en 2 modelos según la batería, con correas que alojan el GPS y la batería; PETG en la Bambu Lab A1 |
| Estuche «Alas» | Al girar 180° el dial con la J, un piñón y dos cremalleras abren las alas y el reloj sube 23,6 mm. 76 × 75 × 73 mm, PETG y 4 imanes |
| Conectividad | BLE con el celular y la [JNOX App](jnox-app.md), WiFi y ESP-NOW con otros aparatos JNOX |
| Software | Firmware propio con LVGL (versión 0.9.1), programado con ayuda de herramientas de IA |

## Qué hace

- Tres esferas (digital, analógica y de actividad), fondos con foto o vídeo y pantalla de bloqueo.
- Apps: actividad, notificaciones con respuestas rápidas, clima, cronómetro, alarma, Pomodoro, sonómetro, mapa y carrera con ruta.
- Control por Bluetooth del celular o del PC: multimedia, presentaciones y ratón aéreo.
- Detección de caídas con cuenta atrás y aviso.
- Mando por ESP-NOW del Gripper J, del seguidor solar, de los [JNOX Controllers](jnox-controllers.md) y del accesorio USB JNOX Link.

<p align="center">
  <img src="../assets/img/jnox-watch-v35-pro-arranque.jpg" alt="Pantalla de arranque del V3.5 Pro con la J" height="280">
  <img src="../assets/img/jnox-watch-v35-pro-estuche-logo.jpg" alt="Estuche «Alas» con el logo J" height="280">
  <img src="../assets/img/jnox-watch-v35-pro-estuche-arriba.jpg" alt="Estuche «Alas» visto desde arriba" height="280">
</p>

## Mi aporte

- Diseño de la carcasa, las correas y el estuche con su mecanismo de apertura, en Autodesk Inventor.
- Ampliación del hardware: micrófono, audio, vibrador y GPS sobre la placa base.
- Firmware y apps del reloj, con ayuda de herramientas de IA.

## Decisiones de diseño

- **Placa comercial para llegar antes:** con una placa de desarrollo validé las funciones del reloj redondo sin diseñar una PCB; lo aprendido irá a una placa propia.
- **Piezas diseñadas para imprimir sin soportes**, con paredes de 2 mm como mínimo, comprobadas capa por capa.
- **Lección de energía:** en reposo el GPS y el amplificador seguían consumiendo; la próxima versión lleva un interruptor de batería.

## Estado

Funcional y en uso diario (firmware 0.9.1).

[← Volver al portafolio](../README.md)
