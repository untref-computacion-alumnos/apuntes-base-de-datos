# Transacciones y Concurrencia

## 1. Concepto de transacción

El término **transacción** se refiere a un conjunto de operaciones que forman
una única **unidad lógica de trabajo**.

Por ejemplo, una transferencia de dinero desde una cuenta corriente a otra
consiste en:

1. Disminuir el saldo de la cuenta de origen en el monto a transferir.
2. Aumentar el saldo de la cuenta de destino en el mismo monto.
3. Registrar el evento, con la fecha y la hora y los datos que describen la
   transacción.

Si se modifica el saldo de la cuenta de origen y un instante después ocurre
una falla (por ejemplo, un apagón), el dinero no llega a la otra cuenta: la
base de datos queda sin integridad, porque se "perdió" dinero.

Otro ejemplo es una **extracción simultánea** de una misma cuenta:

1. $T_1$ extrae \$50 de una cuenta que tiene \$200.
2. $T_2$ hace lo mismo, simultáneamente.
3. ¿Qué saldo "ve" $T_2$? ¿Todavía \$200, o ya \$150?

Según el orden en que se hagan las lecturas y escrituras "simultáneas", el saldo
final puede quedar en \$100 o en \$150. La información no es confiable: si
$T_1$ y $T_2$ quisieran extraer \$200 cada una, a lo mejor podrían hacerlo.

### 1.1. Transacciones de negocio y transacciones en línea

- Una **transacción de negocios** es una interacción en el mundo real, por lo
  general entre una empresa y una persona, en la que se intercambia algo.
- Una **transacción en línea** es la ejecución de un programa que realiza una
  función administrativa o en tiempo real, a menudo accediendo a orígenes de
  datos compartidos, normalmente en nombre de un usuario _online_ (aunque
  algunas transacciones se ejecutan sin conexión, en lote). Ese programa
  contiene los pasos de la transacción de negocios.

### 1.2. Definiciones

1. Un conjunto de una o más operaciones (en la base de datos) que deben
   considerarse como **una sola** desde el punto de vista del éxito o del
   fracaso.
2. La ejecución de un programa que transforma una instancia **correcta** de la
   base de datos en otra instancia **correcta**.

Las transacciones son **unidades de consistencia**. Si cada transacción se
ejecutara aislada no habría problemas de consistencia (salvo por
interrupciones físicas). El sistema tiene que funcionar **como si** cada
transacción estuviera aislada y se ejecutaran de forma consecutiva, pero la
ejecución concurrente no puede tardar más que la serial: cada usuario tiene que
sentir que la base está siempre disponible y que ningún otro usuario se la
puede "arruinar".

```{note} Cuatro conceptos que van juntos
- **Consistencia:** la propiedad estática.
- **Control de concurrencia:** el problema.
- **Seriabilización:** la teoría.
- **Bloqueo (_lockeo_):** la técnica.
```

---

## 2. Propiedades ACID

Son las propiedades que el SGBD debe asegurar para garantizar la integridad de
los datos (Jim Gray y Andreas Reuter, _Transaction Processing_, caps. 1, 7 y
10):

- **Atomicidad (_Atomicity_):** los cambios en la base se producen enteros o,
  en caso de falla, se deshacen los efectos parciales de la transacción. En
  SQL, el cambio se hace permanente con un `COMMIT` y se deshace con un
  `ROLLBACK`.
- **Consistencia (_Consistency_):** la transacción es un cambio entre estados
  correctos; no se viola ninguna de las condiciones de integridad de la base.
  Cuando empieza la transacción todas las entidades están en un estado
  consistente, y cuando termina están de nuevo en un estado consistente (que
  puede ser distinto). Es decir, todas las restricciones de integridad
  referencial y las reglas de negocio siguen siendo verdaderas después de la
  transacción.
- **Aislamiento (_Isolation_):** las transacciones actúan como si estuvieran
  solas (sin concurrencia). Dada una transacción $T$, cualquier otra transacción
  aparece como ejecutada antes o después de $T$.
- **Durabilidad (_Durability_), persistencia o estabilidad:** si el sistema
  falla después de que la transacción se ejecutó con éxito, sus efectos deben
  persistir en la base. Una falla no puede hacer que la base "se olvide" de
  una transacción.

El programador ayuda **definiendo bien las transacciones**, y el administrador
definiendo la configuración del SGBD que mejor funcione para esa aplicación.

**Ejemplo.** Sea $T_i$ una transacción que transfiere 50 de la cuenta $A$ a la
cuenta $B$:

```txt
Ti: leer(A);
    A := A - 50;
    escribir(A);
    leer(B);
    B := B + 50;
    escribir(B)
```

- **Consistencia:** la suma $A + B$ no puede quedar alterada al ejecutar la
  transacción.
- **Atomicidad:** si la ejecución se interrumpe antes de escribir $B$, la base
  no queda consistente ($A + B$ no es la original); por eso el SGBD deja $A$ y
  $B$ como estaban antes de empezar.
- **Durabilidad:** si terminó bien, en la base quedan guardados $A - 50$ y
  $B + 50$.
- **Aislamiento:** aunque otra transacción opere al mismo tiempo sobre alguna
  de las dos cuentas, "se ve" como si se hubiera ejecutado antes o después.

---

## 3. Estados de una transacción

¿Qué significa que una transacción "termine"?

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Activa: BEGIN
    Activa --> Activa: READ / WRITE
    Activa --> ParcialmenteConfirmada: END (ejecutó la última instrucción)
    ParcialmenteConfirmada --> Confirmada: COMMIT
    Activa --> Fallida: fallo
    ParcialmenteConfirmada --> Fallida: fallo
    Fallida --> Abortada: ROLLBACK
    Confirmada --> Terminada
    Abortada --> Terminada
    Terminada --> [*]
```

- **Activa:** está ejecutando sus lecturas y escrituras.
- **Parcialmente confirmada:** ejecutó su última instrucción, pero los
  cambios todavía no son permanentes.
- **Confirmada:** llegó al `COMMIT`; sus cambios son permanentes.
- **Fallida:** se detectó que no puede seguir normalmente.
- **Abortada:** se revirtieron sus cambios (`ROLLBACK`).
- **Terminada:** confirmada o abortada.

---

## 4. Planes de ejecución (_schedules_)

Un **plan de ejecución** (_schedule_) es el desarrollo en el tiempo de la
ejecución de transacciones concurrentes: la ejecución **intercalada** de sus
sentencias. Un _schedule_ mantiene el orden de las operaciones **dentro** de
cada transacción.

Dos operaciones de un plan son **conflictivas** si:

1. Pertenecen a transacciones diferentes,
2. acceden al mismo ítem, y
3. al menos una de las dos escribe sobre el ítem.

**Ejemplo (actualización perdida).** Con $X = 40$, $Y = 85$, $N = 2$ y $M = 3$:

| $T_1$              | $T_2$              |
| ------------------ | ------------------ |
| `leer_item(X)`     |                    |
| `X := X - N`       |                    |
|                    | `leer_item(X)`     |
|                    | `X := X + M`       |
| `escribir_item(X)` |                    |
| `leer_item(Y)`     |                    |
|                    | `escribir_item(X)` |
| `Y := Y + N`       |                    |
| `escribir_item(Y)` |                    |

El resultado correcto (ejecutando una transacción después de la otra) es
$X = 41$ e $Y = 87$. Con este intercalado, en cambio, $T_2$ leyó $X = 40$ antes
de que $T_1$ escribiera, así que termina escribiendo $X = 43$: **se pierde** la
actualización de $T_1$.

**Ejemplo (planes correctos e incorrectos).** Sean $T_1$, que transfiere 50 de
$A$ a $B$, y $T_2$, que transfiere el 10 % de $A$ a $B$, con $A = 1000$ y
$B = 2000$ (suma 3000):

```txt
T1: leer(A); A := A - 50; escribir(A);
    leer(B); B := B + 50; escribir(B)

T2: leer(A); temp := A * 0.1; A := A - temp; escribir(A);
    leer(B); B := B + temp; escribir(B)
```

Si se ejecuta primero $T_1$ y después $T_2$, o primero $T_2$ y después $T_1$, o
con un intercalado en el que $T_2$ lee $A$ recién después de que $T_1$ lo
escribió, la suma $A + B$ se conserva (3000). Pero en un plan como:

| $T_1$                                   | $T_2$                                         |
| --------------------------------------- | --------------------------------------------- |
| `leer(A)`; `A := A - 50`                |                                               |
|                                         | `leer(A)`; `temp := A * 0.1`; `A := A - temp` |
|                                         | `escribir(A)`; `leer(B)`                      |
| `escribir(A)`; `leer(B)`; `B := B + 50` |                                               |
| `escribir(B)`                           |                                               |
|                                         | `B := B + temp`; `escribir(B)`                |

$T_2$ lee $A = 1000$ antes de que $T_1$ escriba, la escritura de $A$ de $T_2$
se pierde ($A = 950$), y $B$ termina en $2000 + 100 = 2100$: la suma pasa a ser
**3050**. Ese plan es incorrecto.

---

## 5. Seriabilización

La ejecución concurrente de varias transacciones es **correcta** si y solo si
su efecto es el mismo que el de ejecutarlas **secuencialmente**, en algún
orden.

- Una **planificación** (_schedule_) para un conjunto de transacciones es un
  ordenamiento de todas sus operaciones que conserva el orden interno de cada
  transacción.
- Una planificación es **secuencial** (_serial_) si todos los pasos de cada
  transacción ocurren consecutivamente. Un plan secuencial siempre es correcto.
- Un plan $S$ de $n$ transacciones es **secuenciable** (_seriabilizable_) si es
  equivalente a algún plan secuencial de esas mismas $n$ transacciones. Decir
  que un plan no secuencial es secuenciable es equivalente a decir que es
  correcto.

Los esquemas de **control de concurrencia** aseguran que se conserve la
propiedad de aislamiento entre transacciones concurrentes.

**Ejemplo.** Con $A = 100$, $B = 200$ y $C = 300$, $T_1$ transfiere 10 unidades
de $A$ a $B$ y $T_2$ transfiere 20 de $B$ a $C$:

::::{tab-set}

:::{tab-item} Secuencial

| $T_1$             | $T_2$             |
| ----------------- | ----------------- |
| lee $A$ (100)     |                   |
| escribe $A = 90$  |                   |
| lee $B$ (200)     |                   |
| escribe $B = 210$ |                   |
|                   | lee $B$ (210)     |
|                   | escribe $B = 190$ |
|                   | lee $C$ (300)     |
|                   | escribe $C = 320$ |

Resultado: $A = 90$, $B = 190$, $C = 320$.

:::

:::{tab-item} Secuenciable

| $T_1$             | $T_2$             |
| ----------------- | ----------------- |
| lee $A$ (100)     |                   |
|                   | lee $B$ (200)     |
| escribe $A = 90$  |                   |
|                   | escribe $B = 180$ |
| lee $B$ (180)     |                   |
|                   | lee $C$ (300)     |
| escribe $B = 190$ |                   |
|                   | escribe $C = 320$ |

Resultado: $A = 90$, $B = 190$, $C = 320$. Es el mismo que el del plan
secuencial: el plan es correcto.

:::

:::{tab-item} No secuenciable

| $T_1$             | $T_2$             |
| ----------------- | ----------------- |
| lee $A$ (100)     |                   |
|                   | lee $B$ (200)     |
| escribe $A = 90$  |                   |
| lee $B$ (200)     |                   |
|                   | escribe $B = 180$ |
|                   | lee $C$ (300)     |
| escribe $B = 210$ |                   |
|                   | escribe $C = 320$ |

Resultado: $A = 90$, $B = 210$, $C = 320$. La suma total pasó de 600 a 620:
$T_1$ leyó $B$ antes de que $T_2$ lo escribiera, y la escritura de $T_2$ se
perdió.

:::

::::

---

## 6. Transacciones en SQL

Para definir el conjunto de operaciones sobre la base que se quiere que se
comporten como **una** transacción se usan:

- **`BEGIN`:** indica el comienzo de la transacción. Desde esa instrucción
  hasta el `COMMIT`, todas las actualizaciones se comportan como una
  transacción.
- **`COMMIT`:** concluye la transacción y "compromete" la base, haciendo
  permanentes los cambios. Además, libera los bloqueos tomados por esas
  sentencias (ver la sección 8).
- **`ROLLBACK`:** revierte los cambios, de modo que la base no queda
  "comprometida". También libera los bloqueos.

Estructura de un programa que maneja transacciones simples:

```txt
begin tran (o begin work)
    instrucción ...
    instrucción SQL ...
    instrucción SQL ...
    if (condición)
        rollback tran   -- se aborta
        ...
    end if
commit tran (a veces es solo end tran)
```

### 6.1. Modos de actualización

- **_Autocommit_:** cada sentencia SQL es una transacción. No hace falta usar
  `COMMIT`, y no tiene sentido usar `ROLLBACK`. En general, si no se usan
  `BEGIN` y `COMMIT`, muchos SGBD asumen este modo.
- **Explícito:** se usa `BEGIN TRAN` (o `BEGIN WORK`) para iniciar la
  transacción, y es necesario `COMMIT` para terminarla o `ROLLBACK` para
  abortarla.
- **Implícito:** ciertas sentencias funcionan como si usaran `BEGIN` y
  `COMMIT`; por ejemplo, las del DDL (`CREATE ...`, `ALTER ...`).

```{tip} Para investigar
Averiguar qué modos usan SQL Server, Oracle y DB2, y cuál es el modo por
defecto en cada uno.
```

### 6.2. _Savepoints_

En la mayoría de los lenguajes procedurales de los SGBD se pueden definir
**_savepoints_**: puntos con nombre dentro de una transacción que permiten
hacer _rollbacks_ **parciales** hasta ese punto y tomar otro camino lógico, es
decir, manejar transacciones que no son "planas" (lineales). De todas formas,
al llegar al `COMMIT` el cambio entero se vuelve estable. Es parecido a las
"transacciones encadenadas o anidadas", pero difiere en el alcance del
`ROLLBACK` y del `COMMIT`.

```txt
begin transaction
    insert ...
    update ...
    savepoint(s1)
    update ...
    savepoint(s2)
    ...
    if (error en la última operación) rollback(s1)
```

```{note} Nota
`SAVEPOINT` no forma parte del estándar ANSI de SQL.
```

**Ejemplo.** Un banco cobra por el uso de los cajeros automáticos. Se quiere
hacer una transferencia de la caja de ahorro (CA) a la cuenta corriente (CC):
si no se puede sacar la plata de la caja de ahorro, no se cobra; pero si el
problema aparece al actualizar la cuenta corriente, se cobra igual. En
Transact-SQL (Sybase / SQL Server):

```sql
BEGIN TRAN;

-- cobrar el uso del cajero
UPDATE cuentas
SET cargo_servicio = cargo_servicio + 1.50
WHERE nro_cuenta = '83165-S';

SAVE TRANSACTION cargo;

-- debitar de la caja de ahorro
UPDATE cuentas
SET saldo = saldo - 100
WHERE nro_cuenta = '83165-S';

IF @@ERROR <> 0 OR @@ROWCOUNT <> 1
BEGIN
    ROLLBACK TRANSACTION cargo; -- deshace solo el débito
    COMMIT TRAN;                -- el cobro queda
    RETURN;
END;

-- acreditar en la cuenta corriente
UPDATE cuentas
SET saldo = saldo + 100
WHERE nro_cuenta = '83165-C';

IF @@ERROR <> 0 OR @@ROWCOUNT <> 1
BEGIN
    ROLLBACK TRAN; -- deshace todo
    RETURN;
END;

COMMIT TRAN;
```

---

## 7. Anomalías de la concurrencia

### 7.1. Lectura sucia (_dirty read_ o _uncommitted read_)

$T_1$ actualiza un dato y $T_2$ lo lee:

1. El dato tiene su valor `ORIGINAL`.
2. $T_1$ lo actualiza a `NUEVO`.
3. $T_2$ lee `NUEVO`.
4. $T_1$, que todavía no había terminado, hace `ROLLBACK`: el dato vuelve a
   `ORIGINAL`.

$T_2$ leyó una información que en realidad **no existe**.

| $T_1$              | $T_2$              |
| ------------------ | ------------------ |
| `leer_item(X)`     |                    |
| `X := X - N`       |                    |
| `escribir_item(X)` |                    |
|                    | `leer_item(X)`     |
|                    | `X := X + M`       |
|                    | `escribir_item(X)` |
| falla, aborta      |                    |

$T_1$ falla y debe devolver $X$ a su valor anterior, pero $T_2$ ya leyó el
valor temporal incorrecto.

### 7.2. Actualización perdida

$T_1$ y $T_2$ actualizan el mismo dato:

1. $T_2$ lee el valor `ORIGINAL`.
2. $T_1$ lo actualiza a `NUEVO1`.
3. $T_2$ lo actualiza a `NUEVO2`.

$T_1$ perdió su modificación. Si todavía no había terminado y necesita hacer
otras operaciones que dependen de ese dato, van a ser incoherentes, porque
asumen `NUEVO1` cuando en realidad el valor es otro. Es el caso del ejemplo de
la sección 4.

### 7.3. Lectura irrepetible

$T_1$ actualiza un dato y $T_2$ lo lee dos veces:

1. $T_2$ lee el valor `ORIGINAL`.
2. $T_1$ lo actualiza a `NUEVO` y hace `COMMIT`.
3. $T_2$ vuelve a leer el dato y obtiene `NUEVO`.

Dentro de la misma transacción, dos valores distintos. Y no parece razonable
prohibir que se repita una lectura dentro de una transacción.

### 7.4. Lectura fantasma

Está englobada en la lectura irrepetible, pero involucra a un **conjunto** de
filas:

1. $T_2$ recupera las filas que cumplen una condición (`WHERE`).
2. $T_1$ inserta una fila que, casualmente, cumple esa condición, y hace
   `COMMIT`.
3. $T_2$ repite la misma consulta y encuentra una fila "fantasma": obtiene un
   conjunto distinto del inicial.

Lo mismo ocurre si $T_1$ modifica (`UPDATE`) una fila existente de modo que
pasa a cumplir la condición del `WHERE`.

**Ejemplo.** Sean:

```sql
-- T29
SELECT SUM(c.saldo)
FROM cuentas AS c
WHERE c.nombre_sucursal = 'Pamplona';

-- T30
INSERT INTO cuentas VALUES ('C-201', 'Pamplona', 900);
```

Si $T_{29}$ no lee la tupla que insertó $T_{30}$, entonces $T_{29}$ se tiene
que ejecutar antes de que $T_{30}$ llegue al `COMMIT`. $T_{29}$ y $T_{30}$ no
acceden a ninguna tupla en común (la que inserta $T_{30}$ todavía no existe) ¡y
sin embargo están en conflicto, por una tupla fantasma!

Una solución es la técnica de **bloqueo del índice**: $T_{29}$ bloquea en modo
compartido el nodo del índice que contiene `'Pamplona'`. Para insertar,
$T_{30}$ tiene que actualizar ese mismo nodo, y para eso necesita un bloqueo
exclusivo, así que tiene que esperar a que $T_{29}$ lo libere.

---

## 8. Bloqueo (_locking_)

El bloqueo de recursos tiene por objetivo evitar las anomalías anteriores: en
definitiva, convierte a las transacciones concurrentes en **seriabilizables**
(ejecutadas como si fueran una después de la otra).

Ítems que se pueden bloquear:

- Páginas.
- Tablas.
- Filas o registros.
- Índices (lo hace el SGBD cuando opera sobre la tabla correspondiente).
- La base de datos entera.
- Algunos SGBD permiten bloquear campos.
- Las bases distribuidas permiten bloquear "nodos".

La unidad de bloqueo se llama **granularidad**.

### 8.1. Modos de bloqueo

Un bloqueo "binario" (sí o no) no es práctico, porque impide incluso que dos
transacciones lean el mismo recurso. En general se usan, por lo menos, dos
modos:

1. **Exclusivo (X):** se puede leer y actualizar el ítem.
2. **Compartido (S, _shared_):** solo se puede leer el ítem.

Compatibilidad (¿se puede conceder el bloqueo pedido, dado el que ya tiene
otra transacción?):

| Pedido \ Concedido | S   | X   |
| ------------------ | --- | --- |
| **S**              | Sí  | No  |
| **X**              | No  | No  |

- Una transacción puede bloquear un ítem si el modo pedido es compatible con
  los bloqueos que ya tienen otras transacciones.
- Muchas transacciones pueden tener bloqueos compartidos sobre un ítem, pero si
  alguna tiene uno exclusivo, ninguna otra puede obtener ningún bloqueo sobre
  él.
- Si una transacción no puede obtener el bloqueo, espera a que la otra libere
  el bloqueo incompatible, y en ese momento lo obtiene.

### 8.2. `LOCK TABLE`

Además de los bloqueos que el SGBD toma solo (según el nivel de bloqueo
configurado), se puede bloquear explícitamente una tabla:

- **`SHARE MODE`:** otras aplicaciones no pueden actualizar (`UPDATE`,
  `DELETE`, `INSERT`) filas o páginas de la tabla, pero sí leerlas.
- **`EXCLUSIVE MODE`:** otras aplicaciones no pueden actualizar ni leer la
  tabla, salvo que la base esté en modo _uncommitted read_ (que permite
  lecturas sucias).
- **`UPDATE MODE`** (en algunos SGBD): permite que otra transacción obtenga un
  bloqueo compartido y lea; se convierte en exclusivo cuando se actualiza.

### 8.3. Bloqueos de granularidad múltiple (_intention locks_)

El SGBD maneja además otros tipos de bloqueo:

- **_Intention-shared_ (IS):** indica un bloqueo explícito, solo compartido,
  sobre un recurso de más bajo nivel (contenido). Por ejemplo, si una
  transacción quiere un bloqueo S sobre una fila, el SGBD intenta conseguir un
  bloqueo IS sobre la tabla que la contiene.
- **_Intention-exclusive_ (IX):** indica un bloqueo explícito, exclusivo o
  compartido, sobre un recurso de más bajo nivel.
- **_Shared and intention-exclusive_ (SIX):** el "padre" está bloqueado
  explícitamente en modo compartido, y los "hijos" en modo exclusivo.

Estos bloqueos de intención permiten poner un bloqueo S o X sobre el padre sin
tener que revisar a todos los hijos.

### 8.4. Problemas del bloqueo

La estrategia habitual es bloquear un ítem hasta el fin de la transacción, pero
hay que elegir con cuidado el tamaño del ítem:

- Si es muy chico, puede ser poco control para una operación grande.
- Si es muy grande, puede provocar problemas de _performance_.

Además, los bloqueos pueden producir:

- **_Deadlock_ (abrazo mortal):** $T_1$ bloquea $A$, $T_2$ bloquea $B$, $T_1$
  necesita $B$ para seguir y $T_2$ necesita $A$. Hay que distinguirlo de una
  transacción muy larga.
- **_Livelock_:** $T_1, T_2, \ldots, T_n$ esperan, todas, por $A$. En general
  se resuelve formando colas y atendiendo primero al que llega primero; aun
  así, suele haber prioridad de los procesos _online_ sobre los _batch_.

Cuando una aplicación encuentra un recurso bloqueado, **espera** a que se
libere. Para asegurar que las aplicaciones puedan continuar siempre, existe un
parámetro (**_locktimeout_** o equivalente) que define cuántos segundos espera
una aplicación por un recurso bloqueado. Cuando se forma una cola, el SGBD
atiende las transacciones en el orden que puede y aborta las que tardan más
que el _timeout_ (asume que están en _livelock_).

**Ejemplo de _deadlock_:**

| $T_3$         | $T_4$       |
| ------------- | ----------- |
| `lock-X(B)`   |             |
| `leer(B)`     |             |
| `B := B - 50` |             |
| `escribir(B)` |             |
|               | `lock-S(A)` |
|               | `leer(A)`   |
|               | `lock-S(B)` |
| `lock-X(A)`   |             |

`lock-S(B)` hace que $T_4$ espere a que $T_3$ libere su bloqueo X sobre $B$, y
`lock-X(A)` hace que $T_3$ espere a que $T_4$ libere su bloqueo S sobre $A$.
Ninguna de las dos puede seguir.

### 8.5. Protocolos de bloqueo

Bloquear no alcanza: también importa **cuándo** se liberan los bloqueos. Por
ejemplo:

```txt
T2: lock-S(A);
    leer(A);
    unlock(A);
    lock-S(B);
    leer(B);
    unlock(B);
    mostrar(A + B)
```

no es suficientemente seriabilizable: si $A$ y $B$ se modifican entre la
lectura de $A$ y la de $B$, la suma puede estar mal.

Un **protocolo de bloqueo** es un conjunto de reglas que siguen las
transacciones al pedir y liberar bloqueos; restringe los órdenes posibles de
las operaciones de cada transacción.

#### Bloqueo en dos fases (_two-phase locking_, 2PL)

Asegura que no se produzcan planes no seriabilizables:

- **Fase 1 (crecimiento):** la transacción puede obtener bloqueos, pero no
  liberarlos.
- **Fase 2 (decrecimiento):** la transacción puede liberar bloqueos, pero no
  obtener nuevos.

Este protocolo asegura la seriabilidad: las transacciones se pueden ordenar
según el momento en que cada una obtiene su último bloqueo. Sus desventajas:

- Algunos planes pueden caer en _deadlock_.
- Puede generar **retrocesos en cascada** (_cascading rollback_): ante la
  falla de una transacción, fallan otras.
- Puede generar planes **no recuperables**, como resultado de un retroceso en
  cascada.

Variantes para evitar estos problemas:

- **2PL estricto:** todos los bloqueos **exclusivos** se mantienen hasta el
  final de la transacción. Soluciona los retrocesos en cascada (ninguna otra
  transacción escribió los mismos ítems), pero sigue teniendo _deadlocks_.
- **2PL riguroso:** **todos** los bloqueos se mantienen hasta el `COMMIT`. La
  idea es que la transacción pida al inicio todos los bloqueos que necesita y
  los libere al finalizar. Soluciona los retrocesos en cascada y los
  _deadlocks_, pero incorpora el problema de **inanición** (una transacción
  puede no ejecutar ninguna operación por un tiempo indefinido).
- **2PL refinado:** agrega dos operaciones: **subir** (pasar de S a X, solo en
  la fase de crecimiento) y **bajar** (pasar de X a S, solo en la fase de
  decrecimiento). Reduce la inanición.

### 8.6. Gestor de bloqueos (_lock manager_)

Es el componente del SGBD que maneja los bloqueos. Mantiene una **tabla de
bloqueos** con los bloqueos concedidos y las solicitudes pendientes,
implementada en general como una **tabla _hash_ en memoria**, indexada por el
nombre del elemento bloqueado. Cada registro guarda:

- El identificador de la transacción que puso el bloqueo.
- El tipo de bloqueo (compartido, exclusivo, ...).
- Un puntero a la cola de solicitudes de bloqueo de ese recurso.

### 8.7. Escalamiento de bloqueos

- Si una aplicación modifica un gran porcentaje de las filas de una tabla,
  puede ser más conveniente obtener un bloqueo restrictivo sobre toda la tabla
  que muchos bloqueos restrictivos sobre cada fila.
- La cantidad máxima de bloqueos depende de la memoria asignada al SGBD y de un
  parámetro (cantidad máxima de _locks_).
- Muchos SGBD hacen **escalamiento de bloqueos:** pasan de un conjunto de
  bloqueos sobre muchos objetos a un bloqueo sobre el objeto que los contiene
  (en general, de un conjunto de filas a la tabla que las contiene).

---

## 9. Niveles de aislamiento

El **nivel de aislamiento** es el grado de interferencia que una transacción
permite a las transacciones concurrentes. A mayor aislamiento, mayor
precisión, pero a costa de menor concurrencia. El objetivo es que el conjunto
de transacciones concurrentes sea **seriabilizable**. Como los niveles de
aislamiento se implementan con estrategias de bloqueo, la mayoría de las veces
no hace falta bloquear recursos de forma explícita.

El estándar SQL-92 define cuatro niveles:

| Nivel de aislamiento                         | Lectura sucia | Lectura irrepetible | Lectura fantasma |
| -------------------------------------------- | ------------- | ------------------- | ---------------- |
| Lectura no comprometida (_read uncommitted_) | Sí            | Sí                  | Sí               |
| Lectura comprometida (_read committed_)      | No            | Sí                  | Sí               |
| Lectura repetible (_repeatable read_)        | No            | No                  | Sí               |
| Secuenciable (_serializable_)                | No            | No                  | No               |

SQL Server implementa los cuatro niveles; Oracle solo implementa lectura
comprometida y secuenciable.

En la terminología de DB2 los niveles se llaman:

- **_Uncommitted read_ (_dirty read_):** el menor nivel; no se bloquean filas.
  Se accede a datos que podrían estar en proceso de actualización, sin haber
  sido comprometidos. Pueden producirse lecturas sucias, irrepetibles y
  fantasmas.
- **_Cursor stability_:** se bloquean filas, pero solo mientras el cursor está
  posicionado en ellas; a medida que el cursor avanza se liberan los bloqueos.
  Si una fila fue actualizada, el bloqueo se mantiene hasta el `COMMIT` o el
  `ROLLBACK`. No hay lecturas sucias, pero sí irrepetibles y fantasmas. Es
  recomendable cuando se necesita la máxima concurrencia para acceder a datos
  reales.
- **_Read stability_:** se bloquean todas las filas que son parte de un
  resultado. Por ejemplo, si se va a actualizar una tabla de 1 000 000 de
  filas pero la condición devuelve 100, solo esas 100 quedan bloqueadas.
- **_Repeatable read_:** las transacciones son completamente seriabilizables:
  se bloquean todas las filas (o páginas) a las que se hace referencia para
  obtener un resultado.

```{tip} Para investigar
Averiguar qué niveles existen en el SGBD que uses, cómo funcionan, cuál es el
nivel por defecto y cuál es el _timeout_ de bloqueo por defecto.
```

---

## 10. Preguntas de repaso

1. ¿Por qué es necesario un mecanismo de bloqueo?
2. Problemas de concurrencia. Soluciones posibles.
3. ¿Para qué usa principalmente el SGBD los _locks_?
4. a) ¿Qué problemas pueden suceder si el SGBD no controla la concurrencia?
   b) Explicar un método que usan algunos SGBD para controlar la concurrencia.
5. Enunciar y explicar las propiedades que deben cumplir las transacciones en
   cualquier aplicación de bases de datos.
6. La atomicidad de una transacción es:
   - a) Que la transacción lleva la base de datos de un estado consistente a
     otro.
   - b) Que nadie ve las modificaciones que hace hasta que se produzca el
     `COMMIT`.
   - c) Que las operaciones se efectúan en su totalidad o no se hacen.
   - d) Ninguna de las anteriores.
7. Indicar cuáles de las siguientes afirmaciones son ciertas al final de la
   ejecución exitosa de estas instrucciones:

   ```txt
   A = 5000
   BEGIN TRANSACTION
       A = 3000
       B = A - 1000
   COMMIT
   A = 2000
   ```

   - a) El valor de $A$ en la base de datos es 5000.
   - b) El valor de $A$ en la base de datos es 3000 y el de $B$, 2000.
   - c) El valor de $A$ en la base de datos es 2000.
   - d) Ninguna de las anteriores.

**Bibliografía de la unidad:** Silberschatz, Korth y Sudarshan, _Fundamentos
de Bases de Datos_, cap. 15 (transacciones), cap. 16 (control de
concurrencia) y cap. 17 (recuperación); Elmasri y Navathe, _Sistemas de Bases
de Datos_, cap. 17 (procesamiento de transacciones) y cap. 18 (técnicas de
control de concurrencia).
