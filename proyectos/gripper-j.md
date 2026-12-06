# Gripper J

*Pinza robótica para brazo SCARA · ESP32-C3 · curso Elementos de Máquinas en Sistemas Mecatrónicos (PUCP)*

![Gripper J: diseño 3D y pieza impresa y armada](../assets/img/gripper-j-3d-vs-real.jpg)

Pinza paralela de dos dedos que diseñé para el brazo SCARA del curso **Elementos de Máquinas en Sistemas Mecatrónicos (EDM)**, del 7.º ciclo de Ingeniería Mecatrónica en la PUCP. Lleva dentro su batería y su electrónica: se atornilla a la brida del brazo, sin cables que crucen las articulaciones, y se controla de forma inalámbrica desde mi reloj [JNOX Watch V3.5 Pro](jnox-watch-v35-pro.md).

> **Primer puesto:** el Gripper J ganó el concurso de grippers del curso en la feria de proyectos de ingeniería de la PUCP (2026). La prueba consistía en ensamblar el gripper en el menor tiempo posible y demostrar que funciona: sujetar objetos, trasladarlos y soltarlos correctamente.

<p align="center">
  <img src="../assets/img/gripper-j-primer-puesto.jpg" alt="Premiación: Elementos de Máquinas, 1.er puesto" height="420">
</p>

## Ficha

| | |
|---|---|
| Tipo | Pinza paralela de 2 dedos con piñón y doble cremallera (módulo 1) |
| Apertura | 1 a 39 mm (19 mm de recorrido por dedo) |
| Fuerza de agarre | 5,6 a 6,7 N por dedo, calculada con el servo bloqueado; carga recomendada de 0,45 a 0,55 kg con factor de seguridad 2 |
| Accionamiento | Microservo SG90 con movimiento en rampa (arranca y frena suave) |
| Control | ESP32-C3 con pantalla OLED de 0,42"; ESP-NOW con el reloj; página web y actualización por WiFi (OTA) |
| Energía | Batería LiPo de 2000 mAh, elevador a 5 V y carga por USB-C |
| Fabricación | 5 piezas en PETG impresas en una Bambu Lab A1 **sin soportes** (4 h 39 min y 76 g de filamento) |
| Masa | ≈ 0,16 kg con la batería |
| Documentación | Informe técnico de 35 páginas con 16 planos: ensamble, despiece y componentes |

<p align="center">
  <img src="../assets/img/gripper-j.jpg" alt="Gripper J con la J en su pantalla" height="320">
  <img src="../assets/img/gripper-j-lateral.jpg" alt="Lateral del Gripper J con el USB-C de carga" height="320">
  <img src="../assets/img/gripper-j-mano.jpg" alt="Gripper J en la mano" height="320">
</p>

<p align="center">
  <img src="../assets/img/gripper-j-3d.png" alt="Modelo 3D del Gripper J" height="360">
  <img src="../assets/img/gripper-j-despiece.png" alt="Vista explosionada: carcasa, electrónica, servo, base, piñón y dedos" height="360">
</p>

## Cómo se controla con el JNOX Watch V3.5 Pro

- La app **Gripper** del reloj se conecta sola por ESP-NOW, sin emparejar, en menos de medio segundo.
- Abrir, cerrar o parar; un anillo que se arrastra lleva la pinza a cualquier apertura, y los botones − / + la mueven de 5° en 5°.
- Los ajustes (ángulos mínimo y máximo, velocidades de apertura y de cierre, sentido) se guardan en el propio gripper.
- La pantalla del gripper enseña lo que pasa: buscando el reloj, enlazado y la posición real de los dedos con la apertura en mm.

![Capturas reales de la app Gripper en el JNOX Watch V3.5 Pro](../assets/img/gripper-j-app-pro35.png)
![Pantalla OLED del gripper: buscando, abierto, paso y cerrado](../assets/img/gripper-j-oled.png)

## Mi aporte

- Diseño mecánico de la pinza y de su montaje en la brida del brazo, con modelo paramétrico y piezas nativas en Autodesk Inventor.
- Cálculo de la fuerza de agarre y comprobaciones de resistencia: diente del piñón (Lewis), engrane, cuello del dedo y corriente del interruptor.
- Planos normalizados de ensamble, despiece y componentes.
- Electrónica interna, firmware del ESP32-C3 y app del reloj (programados con ayuda de herramientas de IA, como explico en el [portafolio](../README.md#uso-de-ia)).

## Decisiones de diseño

- **Piñón y doble cremallera:** un solo servo mueve los dos dedos a la vez y siempre centrados.
- **Todo dentro de la carcasa:** batería, cargador, elevador y ESP32. El brazo solo aporta la brida.
- **Impresión sin soportes:** techos a 45°, puentes cortos y paredes de 2 mm como mínimo; lo comprobé capa por capa antes de imprimir.
- **Verificación antes de fabricar:** colisiones del ensamble en 5 aperturas y holgura del engrane de 0,18 mm por flanco en todo el recorrido.
- **Corrección tras el montaje:** la tuerca del brazo tocaba la batería; añadí un separador de 4 mm en la brida.

## Estado

Construido y probado: control desde el reloj, movimiento con rampa y pantalla. Primer puesto en el concurso de grippers del curso, en la feria de proyectos de ingeniería de la PUCP (2026).

[← Volver al portafolio](../README.md)
