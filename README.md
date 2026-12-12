# Análisis de Señales Mixtas: proyectos grupales (2025)

Proyectos del curso Análisis de Señales Mixtas para Computadores (II Semestre 2025), Instituto Tecnológico de Costa Rica.

> Respaldo sin historial de commits. El repositorio original es [ChrisRC7/crodriguez_rbolanos_isomarribas_kruiz-asm-2025-s2](https://github.com/ChrisRC7/crodriguez_rbolanos_isomarribas_kruiz-asm-2025-s2).

## Proyecto 1: modulación FSK entre Python y ESP32

- Transmite mensajes con FSK: 1000 Hz para el bit 0 y 2000 Hz para el bit 1, con muestreo a 8000 Hz.
- Los mensajes van entre Python y un ESP32, por audio o por Wi-Fi (socket TCP en el puerto 8080).
- `fsk.py` y `main_fsk.py` modulan y demodulan, `fft.py` hace el análisis espectral y `generador_sonidos.py` crea archivos WAV de prueba.
- Los sketches del ESP32 (transmisor, receptor y receptor Wi-Fi) están en `Proyecto1Grupal/Proyecto/ESP32/`.

## Proyecto 2: control de velocidad de una puerta corrediza

- `ModeloFisico/Main.py` identifica el modelo del motor DC a partir de su respuesta al escalón (SciPy, `curve_fit`).
- `PID/PID.ino` es un PID discreto en un ESP32, con sensor ultrasónico HC-SR04 y driver L298N.
- `PID/PIDpolosceros.py` compara un PID bien ajustado con uno mal ajustado por sus polos y ceros.

## Equipo

ChrisRC7, Randall-BL y compañeros del curso. Randall hizo:
- las versiones de FM y FSK;
- la sincronización y la corrección del offset;
- las pruebas con el ESP32 y el manejo de paquetes;
- la extracción del modelo físico.
