# JNOX Controllers

*Mandos inalámbricos para el ecosistema JNOX · ESP32-S3 · carcasa del mando derecho en PETG*

![JNOX Controller derecho: modelo 3D e impreso y armado](../assets/img/jnox-controller-r-3d-vs-real.jpg)

Dos mandos inalámbricos, uno por mano, que nacieron para un proyecto de realidad virtual y que reconvertí en mandos para todo el ecosistema JNOX. Hablan por ESP-NOW sin emparejar, y **cada aparato guarda su propio mapa de botones**: el mismo mando sirve para la calculadora [JNOX SCI](jnox-sci-v0.md), para el [JNOX Watch V3.5 Pro](jnox-watch-v35-pro.md) o como ratón del PC.

## Ficha (por mando)

| | |
|---|---|
| Procesador | ESP32-S3 |
| Controles | Stick analógico con clic, gatillo, grip y botones A, B y SYS |
| Salidas | LED en la esfera de seguimiento y vibrador |
| Conectividad | ESP-NOW (sin emparejar) y Bluetooth (ratón) |
| Energía | Batería recargable con medición de carga |
| Carcasa | Mando derecho v1: dos mitades y teclas en PETG, diseñadas en Autodesk Inventor e impresas en la Bambu Lab A1 |
| Software | Un solo firmware para los dos lados (cada mando sabe cuál es), programado con ayuda de herramientas de IA |

<p align="center">
  <img src="../assets/img/jnox-controller-r.jpg" alt="Mando derecho: stick, botones y LED" height="300">
  <img src="../assets/img/jnox-controller-r-lateral.jpg" alt="Lateral del mando derecho con el logo J" height="300">
</p>
<p align="center">
  <img src="../assets/img/jnox-controller-r-mano.jpg" alt="El mando derecho en la mano" height="240">
  <img src="../assets/img/jnox-controller-r-electronica.jpg" alt="Electrónica del mando antes de la carcasa" height="240">
</p>

## Qué hace

- **Mando del JNOX SCI:** juegos, menús y pantalla del PC, con tres mapas de botones configurables.
- **Ratón Bluetooth** para cualquier aparato, y **ratón aéreo**: el giroscopio mueve el puntero.
- **Modo reloj** con el V3.5 Pro: walkie-talkie y demostraciones.

## Mi aporte

- Reconversión del hardware y firmware nuevo para los dos mandos, con respaldo del firmware anterior.
- Diseño de la carcasa del mando derecho en Autodesk Inventor.

## Decisiones de diseño

- **El mapa de botones vive en el aparato que recibe**, no en el mando: un mismo hardware sirve para todo el ecosistema.
- Los sticks van al ADC1 del ESP32-S3, porque el ADC2 no se puede leer con la radio encendida.

## Estado

Firmware funcional en los dos mandos. Carcasa del mando derecho impresa; la del izquierdo está pendiente.

[← Volver al portafolio](../README.md)
