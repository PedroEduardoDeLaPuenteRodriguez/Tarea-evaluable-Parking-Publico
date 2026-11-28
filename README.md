# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: _______________

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ☑ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ☑ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ☑ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ☑ |

Cada nivel se ha ejecutado 30 veces seguidas (niveles 2, 3 y 4): ninguna ejecución con `ERROR` y ninguna colgada.
El `Util.dormir(5)` de `entrar()` (nivel 2) **no se ha borrado**.

### Qué he hecho en cada nivel

- **Nivel 2 · `synchronized`**: `entrar()`, `salir()` y los tres getters (`getLibres`, `getMaxDentro`, `getRecaudado`) son `synchronized`. Así «comprobar y actuar» es una sola sección crítica.
- **Nivel 3 · Semáforos**:
  - `plazas = new Semaphore(PLAZAS, true)` (contador y justo) y `cajero = new Semaphore(1)` (binario).
  - Coches normales: `plazas.acquire()`. Coche impaciente: `plazas.tryAcquire(400, TimeUnit.MILLISECONDS)`; si falla, escribe «se cansa de esperar y se va» y hace `return`.
  - El `try` empieza justo después de conseguir la plaza y `plazas.release()` está en su `finally`. El cajero también usa `acquire()` + `try/finally` con `cajero.release()`.
  - `Caja` es un monitor: `cobrar`, `getRecaudado` y `getPagos` son `synchronized`.
- **Nivel 4 · Monitor**: todos los métodos `synchronized`; `while (libres == 0) { log; wait(); }` en `entrar()` y `notifyAll()` en `salir()`. Sin semáforos ni esperas activas.

## Capturas

Salida final («CIERRE DEL NIVEL») de los niveles 2, 3 y 4, todo en OK.

**Nivel 2**

```text
===== CIERRE DEL NIVEL 2 =====
Coches que aparcaron: 3 · se fueron sin aparcar: 5
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra (6 €)
  OK     Al cerrar quedan 3 plazas libres
  PERO   5 coches se han ido sin aparcar: nadie espera su turno.
```

**Nivel 3**

```text
===== CIERRE DEL NIVEL 3 =====
Pagos: 7 · recaudado: 14 €
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra
  OK     Al cerrar, el semáforo tiene sus 3 permisos
  Han aparcado 7 de 8 coches (el impaciente puede irse sin aparcar).
```

**Nivel 4**

```text
===== CIERRE DEL NIVEL 4 =====
  OK     Han aparcado los 8 coches (recaudado 16 €)
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     Al cerrar quedan 3 plazas libres
```

## Respuestas a «Para pensar»

_Para responder he hecho cada cambio en una copia y lo he deshecho después. Los números salen de mis ejecuciones; en otra ejecución variarán, porque el orden lo decide el planificador._

### Nivel 1

**1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**

No falla siempre. En mis 10 ejecuciones la comprobación «nunca más coches que plazas» salió OK las 10 veces (máximo 3/3), porque sin la pausa el hueco entre `if (libres > 0)` y `libres--` dura unos nanosegundos y es muy difícil que otro hilo se cuele justo ahí. Pero **eso no significa que sea correcto**: la caja falló en 1 de las 10 ejecuciones (4 € en vez de 6 €), porque `salir()` conserva su `Util.dormir(10)` entre leer y escribir `recaudado`. Y aunque no hubiera ningún fallo visible, el código seguiría teniendo la condición de carrera: el `dormir` solo la hace aparecer más a menudo, no es la causa. Con otra máquina, más carga o más coches podría fallar una vez entre mil.

**2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**

No se arregla nada. En 5 ejecuciones salieron los dos `ERROR` de siempre (máximo 8/3 coches a la vez y la caja con 10-14 € en vez de 16 €). `libres--` y `libres = libres - 1` son lo mismo: leer, restar y escribir, tres pasos que otro hilo puede intercalar. Además, el fallo principal no está en esa línea sino en que comprobar (`libres > 0`) y actuar (restar) no son atómicos: el coche 2 ya ha visto «hay plaza» cuando el coche 1 todavía no ha restado. Se arregla con exclusión mutua (`synchronized`), no reescribiendo la operación.

### Nivel 2

**3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**

Que leería un valor que ya no corresponde a «mi» entrada. Lo probé escribiendo `getLibres()` justo después de `entrar()` y en una ejecución salió: `Coche-1 entra. devuelto=2  getLibres() después=0`. Entre que el coche 1 salió de `entrar()` y llamó a `getLibres()`, los coches 7 y 8 entraron y se llevaron las otras dos plazas. Cada llamada a un método `synchronized` es atómica por separado, pero **dos llamadas seguidas no lo son**: el cerrojo se suelta entre ellas. Devolver el valor desde dentro de `entrar()` lo hace en la misma sección crítica, así que es coherente con lo que ese coche hizo.

**4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**

Falla «La caja cuadra». En 12 ejecuciones falló 3 veces (4 € en vez de 6 €), siempre con el mismo patrón: dos coches pagan a la vez, los dos leen `recaudado`, duermen 10 ms y escriben cada uno su suma, así que un pago se pierde (lost update). Las otras dos comprobaciones salieron OK en esas ejecuciones, pero no están a salvo: `entrar()` sigue siendo `synchronized`, pero eso no excluye a `salir()`, que toca `libres` y `dentro` sin cerrojo, así que `libres++` y `libres--` podrían pisarse. Un solo método sin sincronizar basta para que vuelva la carrera.

### Nivel 3

**5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**

En mis 10 ejecuciones **sí** siguieron entrando en el mismo orden: 3, 4, 5, 6, 7 (los coches 1 y 2 aparecen a veces como «2 1» pero es solo el orden en que escriben la línea de log). Eso se debe a que en este programa los coches llegan separados 20 ms y se ponen todos en cola antes de que se libere ninguna plaza. Sin `true` el semáforo **no garantiza** el orden: un coche que llega justo cuando se libera un permiso puede cogerlo antes que los que llevan tiempo esperando (barging). Con muchos coches llegando continuamente, alguno podría quedarse esperando sin fin (inanición); el semáforo justo lo evita a cambio de algo menos de rendimiento. Que en mis ejecuciones no se viera diferencia no prueba que sea equivalente.

**6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**

Cuando salta una excepción entre el `acquire()` y el `release()`. Con el programa normal no se nota, pero lo probé forzando que el coche 2 lance una excepción al cobrar: con `release()` en el `finally` el cierre salió todo OK (3 permisos al terminar); con `release()` fuera del `finally`, el coche 2 murió con la excepción sin devolver su plaza y salió `ERROR Al cerrar, el semáforo tiene sus 3 permisos`. Esa plaza se pierde para siempre y el parking «encoge»: si pasa tres veces, nadie más podrá entrar y los que esperan se quedan bloqueados.

**7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**

- Con **`Semaphore(2)`** el cajero deja de ser exclusivo: pueden pagar dos conductores a la vez. Lo vi en el log: el coche 1 pagó a los 0,51 s y el coche 2 a los 0,52 s, con 50 ms de pago cada uno, así que coincidieron dentro del cajero (permisos libres del cajero: 0). Las comprobaciones salen igualmente OK porque la `Caja` sigue siendo `synchronized`, pero el recurso «un solo cajero» ya no se respeta.
- Con **`Semaphore(0)`** nadie consigue nunca el permiso: es un bloqueo. Los tres coches que entran se quedan para siempre en `cajero.acquire()` con su plaza cogida, los coches 4 a 7 esperan eternamente en `plazas.acquire()`, y solo el coche 8 se marcha (por su tiempo de 400 ms). El programa no termina nunca (tuve que matarlo con `timeout`).

### Nivel 4

**8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**

Un coche que espera plaza está en `WAIT` (`WAITING`): está dentro de `wait()` sin tiempo, y solo despierta cuando otro hilo hace `notifyAll()`. Un coche aparcado está en `TWAIT` (`TIMED_WAITING`): está en `Util.dormir(...)`, es decir, `Thread.sleep(ms)`, y despierta él solo cuando pasa el tiempo. En mi panel: `C1=TWAIT C2=WAIT C3=TWAIT C4=WAIT C5=TWAIT ...` (1, 3 y 5 aparcados; 2, 4, 6, 7 y 8 esperando). No son lo mismo porque la causa de la espera es distinta: uno depende de que **otro hilo cambie algo** y el otro solo del **reloj**. Tampoco aparece `BLK` en los que esperan: `wait()` suelta el cerrojo mientras duerme, y `BLOCKED` es el estado de quien intenta *entrar* en un `synchronized` y no puede.

**9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**

En mis 15 ejecuciones con `notify()` todo salió OK. Aquí funciona porque todos los que esperan esperan lo mismo (una plaza): da igual a cuál despierte, ese podrá entrar. Dejaría de funcionar cuando en el mismo monitor esperan hilos con condiciones **distintas**, como en el **productor-consumidor**: los productores esperan «hay hueco» y los consumidores esperan «hay dato». Si un consumidor hace `notify()` y despierta a otro consumidor (con el buffer vacío), ese vuelve a dormirse y el aviso se pierde; el productor que sí podría avanzar sigue dormido. Pueden acabar todos en `WAIT` para siempre (bloqueo). `notifyAll()` despierta a todos y cada uno comprueba su condición.

**10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**

Falla «Nunca hubo más coches que plazas». En mis 40 ejecuciones falló **las 40 veces**, siempre con `máximo 7/3` (la guía decía «probablemente no falle», pero en mi caso fallaba siempre porque `notifyAll()` despierta a muchos coches a la vez). Las demás comprobaciones salieron OK porque al final todos salen y la caja suma bien; el error está en el interior del parking durante la ejecución. Secuencia:

1. Entran los coches 1, 2 y 3 (`libres = 0`). Los coches 4, 5, 6, 7 y 8 llegan, ven `libres == 0` y se duermen en `wait()`.
2. El coche 1 termina y llama a `salir()`: `libres = 1` y `notifyAll()` despierta a los 5 coches que esperaban.
3. El coche 4 coge el cerrojo primero y hace `libres--` (`libres = 0`). Correcto.
4. El coche 5 consigue el cerrojo. Con `if` **no vuelve a comprobar** `libres == 0`: ya pasó el `if` antes de dormirse. Hace `libres--` y `libres = -1`. Igual con 6, 7 y 8.
5. Resultado: `libres` negativo y muchos más coches dentro que plazas (llegué a ver 7 a la vez con solo 3 plazas).

Con `while`, el coche 5 al despertar vuelve a evaluar `libres == 0`, ve que es verdad y se duerme otra vez. Además un `wait()` puede despertar sin que nadie lo haya avisado (despertar espurio), así que la condición hay que volver a comprobarla siempre.

## Uso de IA

He usado **Claude (Anthropic)**, que no es el NotebookLM del módulo, y soy consciente de que en las prácticas evaluables la única IA permitida es NotebookLM. Lo declaro tal cual:

- **Código:** Claude programó los niveles 2, 3 y 4 (TODO 2a-2c, 3a-3g y 4a-4c) a partir del proyecto base y de la guía.
- **Pruebas:** ejecutó cada nivel 30 veces y probó en copias los cambios de las preguntas «Para pensar» (sin `dormir`, `libres = libres - 1`, sin `synchronized` en `salir()`, sin `true`, `release()` fuera del `finally`, semáforo del cajero a 2 y a 0, `notify()` y `if` en lugar de `while`).
- **README:** redactó las respuestas a partir de esas ejecuciones y preparó las capturas y los commits.

Los números del README son de esas ejecuciones y pueden variar en otras.
