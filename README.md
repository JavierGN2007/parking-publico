# Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · Sincronización de varios hilos · 2.º A DAM · 2026/2027 · Java 17, sin dependencias.

Un parking de **3 plazas** al que llegan **8 coches** (8 hilos) a la vez. El mismo problema resuelto cuatro veces, de peor a mejor:

| Nivel | Clase | Qué se aprende | ¿Funciona? |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Condición de carrera: comprobar y actuar no es atómico | No: más coches que plazas y la caja no cuadra |
| 2 | `Nivel2Synchronized` | Monitor con `synchronized` (exclusión mutua) | Sí, pero si está lleno el coche se va |
| 3 | `Nivel3Semaforos` | `Semaphore` contador (plazas), binario (cajero), justo y `tryAcquire` con tiempo | Sí, y los coches esperan su turno |
| 4 | `Nivel4Monitor` | El mismo parking con `while` + `wait()` + `notifyAll()` y un panel demonio con los estados | Sí |

`Util` tiene lo común: `dormir()`, `azar()`, `log()` (con instante y nombre del hilo) y `comprobar()`.

## Abrirlo en IntelliJ IDEA

1. *File > Open* y elegir esta carpeta.
2. Clic derecho en `src` > *Mark Directory as > Sources Root*.
3. *File > Project Structure > Project*: SDK 17 o superior.
4. Abrir `Nivel1SinControl.java` y pulsar el triángulo verde junto a `main`.

## Desde la terminal

```bash
javac --release 17 -encoding UTF-8 -d out src/parking/*.java
java -cp out parking.Nivel1SinControl
java -cp out parking.Nivel2Synchronized
java -cp out parking.Nivel3Semaforos
java -cp out parking.Nivel4Monitor
```

Cada nivel termina con unas líneas `OK` / `ERROR` que comprueban si el parking ha funcionado. Ejecuta cada nivel **varias veces**: con hilos, cada ejecución es distinta.

## Capturas
#### Nivel 2 (`Nivel2Synchronized`)
![Cierre Nivel 2 en OK](capturas/nivel2.png)

#### Nivel 3 (`Nivel3Semaforos`)
![Cierre Nivel 3 en OK](capturas/nivel3.png)

#### Nivel 4 (`Nivel4Monitor`)
![Cierre Nivel 4 en OK](capturas/nivel4.png)

## Tabla de estados

| Nivel | Clase principal | Sincronización / Mecanismo | Resultado observado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| Nivel 1 | `Nivel1SinControl` | Sin control (condición de carrera) | Se superan las plazas, salen plazas negativas y la caja falla | Completado |
| Nivel 2 | `Nivel2Synchronized` | Métodos `synchronized` | Todo en `OK`; aparcan 3 coches y 5 se van sin esperar | OK |
| Nivel 3 | `Nivel3Semaforos` | `Semaphore(PLAZAS, true)`, `Semaphore(1)` y `Caja` sincronizada | Los coches esperan su turno, el impaciente se va a los 400 ms y todo sale `OK` | OK |
| Nivel 4 | `Nivel4Monitor` | `synchronized` + `while` + `wait()` + `notifyAll()` | Aparcan los 8 coches, el panel muestra los estados y todo sale `OK` | OK |
