# Seguidor solar de dos ejes

*Proyecto final de Electrotecnia Industrial (PUCP) · controlado con la placa JNOX V3 · nota 18/20*

![Seguidor solar: diseño 3D y prototipo construido y probado al sol](../assets/img/seguidor-solar-3d-vs-real.jpg)

Seguidor solar de dos ejes que orienta un panel de 12 V hacia la zona más brillante del cielo y, con la energía que capta, carga una batería y acciona una pequeña bomba de riego. Fue el proyecto final del curso **Electrotecnia Industrial**, hecho en un equipo de cuatro estudiantes. Funcionó, cumplió todos los requisitos del curso y obtuvo **18 de 20**.

<p align="center">
  <img src="../assets/img/seguidor-solar.gif" alt="El seguidor solar moviendo el panel en la prueba en exteriores" width="300"><br>
  <sub>Prueba en exteriores: el panel se reorienta solo.</sub>
</p>

## Ficha

| | |
|---|---|
| Orientación | 2 ejes con dos servos SG90: acimut de 180° y elevación de 0° a 180° con volteo sobre el cenit |
| Sensor solar | 4 fotorresistencias en cuadrantes con un septo separador |
| Control | Placa de mi **JNOX Watch V3** (ESP32-S3) reutilizada como controlador; corrige cada 60 s con banda muerta de ±5° |
| Energía | Panel de 12 V, cargador solar con MPPT (CN3791), batería LiPo de 2000 mAh, reductor a 5 V para los servos y medición de potencia con INA219 |
| Carga útil | Motor DC que representa la bomba: 2 riegos diarios de 15 min, con corte si la batería baja de 3,4 V |
| Interfaz | Pantalla OLED con 3 botones y menús de calibración; app **Seguidor solar** en el [JNOX Watch V3.5 Pro](jnox-watch-v35-pro.md) por ESP-NOW |
| Carcasa y mecanismo | 7 piezas en PLA impresas en la Bambu Lab A1 sin soportes; los cables pasan por dentro del eje |
| Costo del prototipo | S/ 130,40, un 29 % menos de lo previsto gracias a reutilizar la placa JNOX V3 |

<p align="center">
  <img src="../assets/img/seguidor-solar.jpg" alt="Seguidor solar al sol" height="300">
  <img src="../assets/img/seguidor-solar-detalle.jpg" alt="Detalle: pantalla OLED en la caja y motor de la bomba" height="300">
  <img src="../assets/img/seguidor-solar-cenital.jpg" alt="Seguidor solar visto desde arriba" height="300">
</p>

<p align="center">
  <img src="../assets/img/seguidor-solar-volteo-3d.png" alt="Modelo 3D: panel en volteo a 150°" height="300">
  <img src="../assets/img/seguidor-solar-caja-3d.png" alt="Modelo 3D: caja con la placa JNOX V3 y los módulos" height="300">
</p>

![Pantallas del seguidor (OLED) y de la app del reloj](../assets/img/seguidor-solar-interfaz.png)

## Resultados de la prueba en exteriores (24 de noviembre de 2026, cielo nublado)

- Error de apuntamiento dentro de ±5° el 75 % del tiempo.
- Siguiendo la zona más brillante del cielo, el panel captó **1,81 veces** la energía de un panel fijo durante 73 minutos.
- 5 volteos completos sin colisiones.
- Registro de datos en la memoria del seguidor, descargado por USB-C en CSV.

## Mi aporte (equipo de 4)

- La placa de control: reutilicé mi JNOX V3 y documenté el cableado de cada módulo.
- El diseño de la carcasa y del mecanismo de dos ejes en Autodesk Inventor, listo para imprimir sin soportes.
- El firmware del ESP32-S3 (seguimiento, calibración desde la pantalla, riego y registro) y la app del reloj, programados con ayuda de herramientas de IA.

## Decisiones de diseño

- **Reutilizar la placa JNOX V3** evitó tres semanas de importación de una PCB nueva y bajó el costo.
- **Calibración desde la pantalla:** el orden de las fotorresistencias y el desfase de los servos se corrigen en minutos, sin reprogramar.
- **Modo cielo cubierto:** con luz difusa el panel se queda horizontal para no gastar energía moviendo los servos.
- **Volteo sobre el cenit:** cubre todo el cielo con servos de solo 180°.
- **Lo que aprendí:** medir el panel antes de diseñar. El panel vendido como "5 W" entregaba unos 1,75 W, y hubo que rehacer el balance de energía.

<p align="center">
  <img src="../assets/img/seguidor-solar-huerto.jpg" alt="El seguidor solar al aire libre" height="300">
</p>

[← Volver al portafolio](../README.md)
