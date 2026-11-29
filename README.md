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

## Preguntas "Para pensar"

### Nivel 1
* **Quita la línea Util.dormir(5); de entrar() y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?:** Puede fallar menos veces porque se reduce la ventana de carrera, pero no es correcto. La condición de carrera sigue ahí y volverá a fallar en cuanto cambie el planificador
* **Si cambias libres-- por libres = libres - 1, ¿se arregla algo? ¿Por qué?:** Ese cambio no arregla nada, porque sigue sin ser atómico ni estar sincronizado y dos hilos pueden pisarse al actualizar el contador

### Nivel 2
* **entrar() devuelve las plazas que quedan en vez de que el coche las lea después con getLibres(). ¿Qué podría pasar si las leyera después?:** Si se leen después fuera del bloque sincronizado, otro hilo puede entrar o salir antes y el dato ya no correspondería al momento de entrar
* **Quita synchronized solo de salir(). ¿Qué comprobación puede fallar ahora?:** Puede fallar la comprobación de la caja y de las plazas al cerrar, porque varios coches pueden modificar la recaudación o las plazas a la vez

### Nivel 3
* **Cambia new Semaphore(PLAZAS, true) por new Semaphore(PLAZAS). Ejecuta varias veces. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?:** Ya no se respeta el orden de llegada, y con muchos coches, puede ocurrir que algún hilo tarde mucho en entrar
* **Mueve plazas.release() fuera del finally, justo después de pagar. Con el código actual sigue funcionando. ¿En qué situación dejaría de hacerlo?:** Falla si ocurre una excepción o interrupción antes de llegar a esa línea, porque no se liberaría el permiso y se perdería una plaza
* **¿Qué pasaría si el cajero fuera new Semaphore(2)? ¿Y new Semaphore(0)?:** Con 2 podrían pagar dos coches a la vez; con 0 empieza sin permisos y el primer coche que haga acquire() se quedaría bloqueado esperando

### Nivel 4
* **En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?:** Esperar plaza es WAITING y aparcado es TIMED_WAITING. No son el mismo porque uno espera una notificación sin límite y el otro duerme un tiempo concreto
* **Cambia notifyAll() por notify(). Aquí sigue funcionando: todos los que esperan quieren lo mismo, una plaza. ¿En qué tipo de programa dejaría de funcionar? Piensa en el productor-consumidor:** Aquí vale porque todos esperan lo mismo (una plaza), pero en un productor-consumidor puede despertar a un hilo que no pueda avanzar y no despertar al que sí puede, provocando bloqueo
* **Cambia el while por if y ejecuta muchas veces. Probablemente no falle. ¿Quiere eso decir que es correcto?:** Aunque no falle en muchas ejecuciones, no es correcto. Si notifyAll() despierta a varios y uno coge la plaza, el siguiente con if no reevaluaría la condición y entraría sin plaza libre


