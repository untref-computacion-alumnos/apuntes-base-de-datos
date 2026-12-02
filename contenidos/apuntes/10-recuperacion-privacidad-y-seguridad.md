# Recuperación, Privacidad y Seguridad

## 1. Consistencia e integridad

- **Consistencia de los datos:** es el estado coherente de toda la
  información que contiene y relaciona la base, en el cual la información
  cumple las necesidades o expectativas de quien la requiere. Se refiere al
  estado de corrección y completitud de los datos ingresados: que sus valores
  sean válidos de acuerdo a las políticas del negocio (el "minimundo").
- **Integridad** (según Korth y Silberschatz): proporciona un medio de
  asegurar que los cambios que hacen en la base los usuarios autorizados no
  provoquen una pérdida de la consistencia de los datos.

Las restricciones de integridad definidas sobre las tablas (ver
[](#sql-constraints)), las propiedades ACID de las transacciones que garantiza
el SGBD (ver [](./09-transacciones-y-concurrencia.md)), la privacidad, la
autenticación, la seguridad y los mecanismos de recuperación son herramientas
de la base de datos contra los daños accidentales.

```{warning} Importante
Si se pierde la integridad, también se pierde la consistencia.
```

---

## 2. Recuperación

### 2.1. Fallas posibles

- **Fallas del sistema** (por ejemplo, una interrupción del suministro
  eléctrico): afectan a todas las transacciones que se están ejecutando, pero
  no dañan físicamente la base. Se conocen también como **caídas suaves**.
- **Fallas de los medios de almacenamiento** (por ejemplo, un aterrizaje de
  cabezas en el disco): sí dañan la base, o una porción de ella, y afectan al
  menos a las transacciones que están usando esa porción. A veces se las llama
  **caídas duras**.

Para protegerse se usan dos herramientas complementarias:

- **_Backup_:** asegura la consistencia en un estado **anterior**.
- **_Logs_ (bitácora):** aseguran la consistencia **actual**, es decir, hasta
  la última transacción que hizo `COMMIT`.

Para manejar las fallas del sistema hay dos problemas:

1. Definir correctamente la transacción: responsabilidad del **programador**.
2. Asegurar que se haga completa o que se vuelva atrás: responsabilidad del
   **SGBD**.

### 2.2. El _log_

El _log_ contiene entradas como las siguientes:

| Entrada                                    | Significado                                                          |
| ------------------------------------------ | -------------------------------------------------------------------- |
| `[start_transaction, T]`                   | Comenzó la transacción $T$.                                          |
| `[write_item, T, X, valor_ant, valor_act]` | $T$ cambió el ítem $X$ del valor `valor_ant` al valor `valor_act`.   |
| `[read_item, T, X]`                        | $T$ leyó el valor del ítem $X$.                                      |
| `[commit, T]`                              | $T$ confirma que todos sus efectos deben ser permanentes en la base. |
| `[abort, T]`                               | $T$ abortó, así que ninguno de sus cambios debe ser permanente.      |

Además guarda el estado de cada transacción (activa, confirmada o abortada).

La recuperación implica dos tipos de acciones:

1. **Durante las transacciones**, guardar la información necesaria para poder
   "restaurar" la base hasta un estado consistente (el _log_). Cada vez que una
   transacción va a hacer una operación en la base, se agrega un registro al
   _log_. Esta actualización se hace en general en un _buffer_ en memoria, así
   que cuando una transacción confirma hay que bajar a disco todo su _log_ que
   todavía no esté guardado.
2. **Cuando se produce la falla**, hacer las acciones necesarias para
   recuperar la información y volver la base a un estado consistente.

```{warning} Importante
Nunca se pueden perder a la vez la base y el _log_: tienen que estar en
**discos distintos**, y hay que hacer respaldos independientes de uno y de
otro.
```

### 2.3. Puntos de revisión (_checkpoints_)

Cada cierto intervalo previamente establecido (por lo general, cuando se grabó
una cantidad determinada de entradas en la bitácora), el sistema establece
automáticamente un **punto de revisión** (_checkpoint_), que implica:

- Grabar físicamente el contenido de los _buffers_ de datos en la base física.
- Grabar físicamente un registro especial de punto de revisión en la bitácora.
  Ese registro incluye la lista de todas las transacciones que se estaban
  ejecutando en ese momento.

**Ejemplo (Date).** Sea $t_c$ el momento del último _checkpoint_ y $t_f$ el de
la falla:

```txt
              tc (checkpoint)            tf (falla)
                    |                        |
T1  |-------|       |                        |
T2       |----------|--------|               |
T3       |----------|------------------------|-->
T4                  |     |--------|         |
T5                  |             |----------|-->
```

- $T_1$ terminó antes del _checkpoint_: no entra en absoluto en el proceso de
  reinicio, porque sus modificaciones se grabaron físicamente en la base en
  $t_c$.
- $T_2$ y $T_4$ terminaron (`COMMIT`) antes de la falla: hay que **rehacerlas**
  (_redo_).
- $T_3$ y $T_5$ no habían terminado al momento de la falla: hay que
  **anularlas** (_undo_).

### 2.4. _Log_ de actualización diferida

En la **actualización diferida**, los cambios se graban en la base recién
después de registrar el `COMMIT` en el _log_. Por ejemplo, con $A = 1000$ y
$B = 2000$, y una transacción $T$ que transfiere 50 de $A$ a $B$:

1. El programa dice `BEGIN TRAN` (o la transacción está "activa" de alguna
   manera): se escribe en el _log_ `(T, start)`.
2. Se trae al _buffer_ lo que el programa lee ($A = 1000$, $B = 2000$), y se
   modifica en memoria ($A = 950$, $B = 2050$).
3. Se escribe en el _log_ `(T, A, 950)` y `(T, B, 2050)`.
4. El programa dice `COMMIT`: se escribe en el _log_ `(T, commit)`.
5. Recién entonces se graban en el disco los nuevos valores de $A$ y $B$.

Si hay una falla, al recuperar, el SGBD lee el _log_ y, ante cada
`(T, start)`:

- Si **no** encuentra `(T, commit)`: en la base todavía no se guardó nada, así
  que **ignora** la transacción. En la base queda $A = 1000$ y $B = 2000$.
- Si encuentra `(T, commit)`: no sabe si realmente se llegó a grabar en la
  base, así que toma los datos del _log_ y repite la transacción (se puede
  hacer $n$ veces sin problemas). Esto se llama **_redo_**. En la base queda
  $A = 950$ y $B = 2050$.

### 2.5. _Log_ de actualización inmediata

En la **actualización inmediata**, los cambios se pueden grabar en la base
antes del `COMMIT`, así que el _log_ guarda también el valor **anterior**:

1. `BEGIN TRAN`: se escribe en el _log_ `(T, start)`.
2. Se trae al _buffer_ lo que el programa lee ($A = 1000$, $B = 2000$), y se
   modifica en memoria ($A = 950$, $B = 2050$).
3. Se escribe en el _log_ `(T, A, 1000, 950)` y `(T, B, 2000, 2050)`.
4. Se graban en el disco los nuevos valores de $A$ y $B$.
5. El programa dice `COMMIT`: recién después de guardar en el disco se graba
   en el _log_ `(T, commit)`.

Si hay una falla, al recuperar, el SGBD lee el _log_:

- Si **no** encuentra `(T, commit)`: no sabe si se alcanzó a actualizar la base
  ni si realmente se quería actualizar con esos datos, así que vuelve la
  transacción atrás usando los valores anteriores. Esto se llama **_undo_**. En
  la base queda $A = 1000$ y $B = 2000$.
- Si encuentra `(T, commit)`: no sabe si se alcanzó a grabar en la base, así
  que toma los datos del _log_ y repite la transacción (**_redo_**). En la base
  queda $A = 950$ y $B = 2050$.

| Tipo de _log_           | ¿Qué guarda?           | Sin `commit` en el _log_ | Con `commit` en el _log_ |
| ----------------------- | ---------------------- | ------------------------ | ------------------------ |
| Actualización diferida  | Solo el valor nuevo    | Nada (se ignora)         | _Redo_                   |
| Actualización inmediata | Valor anterior y nuevo | _Undo_                   | _Redo_                   |

### 2.6. Ejemplo de recuperación con actualización inmediata

Se parte de $A = 25$, $B = 5$ y $D = 10$, con el siguiente _log_:

```txt
<T1, start>
<read, T1, A>
<read, T1, D>
<write, T1, D, 10, 20>
<T1, commit>
<checkpoint>
<T2, start>
<read, T2, B>
<write, T2, B, 5, 12>
<T4, start>
<read, T4, B>
<write, T4, B, 12, 15>
<T3, start>
<write, T3, A, 25, 30>
<read, T4, A>
<write, T4, A, 30, 20>
<T4, commit>
<read, T2, D>
<write, T2, D, 20, 25>
--- caída del sistema ---
```

Se pide: a) describir el proceso de recuperación, indicando qué transacciones
deben rehacerse y cuáles deshacerse, los retrocesos en cascada que se puedan
producir, y con qué valores quedan $A$, $B$ y $D$; b) describir el proceso si
se pierde la base, sabiendo que hay copia de seguridad de la base y de los
_logs_ hecha el día anterior.

Evolución de los valores según el _log_:

| Entrada                  | $A$                        | $B$ | $D$ |
| ------------------------ | -------------------------- | --- | --- |
| Situación inicial        | 25                         | 5   | 10  |
| `<write, T1, D, 10, 20>` | 25                         | 5   | 20  |
| `<checkpoint>`           | se graba en disco $D = 20$ |     |     |
| `<write, T2, B, 5, 12>`  | 25                         | 12  | 20  |
| `<write, T4, B, 12, 15>` | 25                         | 15  | 20  |
| `<write, T3, A, 25, 30>` | 30                         | 15  | 20  |
| `<write, T4, A, 30, 20>` | 20                         | 15  | 20  |
| `<write, T2, D, 20, 25>` | 20                         | 15  | 25  |

**a)** Se lee el _log_ hacia atrás, hasta el _checkpoint_ (que ya salvó los
datos a disco), haciendo **_undo_** de las transacciones que no hicieron
`COMMIT`:

- **_Undo_ de $T_2$** (no llegó al `COMMIT`).
- $T_4$ leyó $B$ después de que lo escribiera $T_2$, es decir, se apoyó en un
  resultado de $T_2$ que nunca se confirmó: aunque $T_4$ hizo `COMMIT`, hay que
  retrotraerla **en cascada**: **_undo_ de $T_4$**.
- **_Undo_ de $T_3$** (no llegó al `COMMIT`; además, $T_4$ leyó el valor de $A$
  que escribió $T_3$).

No hay que hacer _redo_ de ninguna transacción, porque la única que había hecho
`COMMIT` después del _checkpoint_ ($T_4$) fue retrotraída. Situación final:
$A = 25$, $B = 5$, $D = 20$.

```{note} Nota
El retroceso en cascada de $T_4$ es posible porque leyó datos no
confirmados. Es justamente lo que evita el protocolo de bloqueo en dos fases
**estricto** (ver [](./09-transacciones-y-concurrencia.md)).
```

**b)** Se recupera la base desde el _backup_, que la deja en la situación
inicial ($A = 25$, $B = 5$, $D = 10$), y se hace **_redo_ de $T_1$** con el
_log_: $D = 20$. No hace falta ningún otro _redo_, porque ahí está el
_checkpoint_. Situación final: $A = 25$, $B = 5$, $D = 20$.

---

## 3. Privacidad

### 3.1. Usuarios y permisos

```sql
-- crear un usuario (hay usuarios que se crean con la base: investigar en cada SGBD)
CREATE USER nombre_usuario IDENTIFIED BY palabra_clave;

-- borrar un usuario
DROP USER nombre_usuario;
DROP USER nombre_usuario CASCADE;

-- conceder / quitar el permiso de conexión
GRANT CONNECT TO nombre_usuario;
REVOKE CONNECT FROM nombre_usuario;
GRANT CONNECT TO PUBLIC;

-- conceder / quitar el permiso para crear tablas
GRANT RESOURCE TO nombre_usuario;
REVOKE RESOURCE FROM nombre_usuario;

-- permisos para operar sobre tablas
GRANT SELECT, INSERT, UPDATE ON nombre_tabla TO PUBLIC;
GRANT ALL ON nombre_tabla TO nombre_usuario;
GRANT DELETE ON nombre_tabla TO nombre_usuario WITH GRANT OPTION;
```

- Por defecto, un usuario no se borra si tiene recursos creados (tablas,
  etc.), salvo que se indique explícitamente la opción `CASCADE`.
- `WITH GRANT OPTION` significa que quien recibe el permiso puede, a su vez,
  otorgarlo a otros.

(vistas-with-check-option)=

### 3.2. Vistas con `WITH CHECK OPTION`

Las vistas permiten mostrarle a cada usuario solo una parte de los datos:

```sql
CREATE VIEW empleados_adm AS
SELECT
    e.apellido,
    e.nombre,
    e.sexo,
    e.seccion
FROM empleados AS e
WHERE e.seccion = 'Administracion'
WITH CHECK OPTION;
```

Con la cláusula `WITH CHECK OPTION` no se permiten modificaciones que hagan que
las filas dejen de ser devueltas por la vista: todas las filas insertadas o
actualizadas mediante la vista deben seguir siendo visibles a través de ella.
En el ejemplo no se puede modificar el campo `seccion` (porque la fila dejaría
de aparecer en la vista), pero sí los demás. Y con un `INSERT` sobre la vista
solo se pueden ingresar filas con `seccion = 'Administracion'`.

### 3.3. DBA y dueños de objetos

El **DBA** (por ejemplo, en Informix) puede:

- Dar cualquier privilegio sobre la base a otro usuario.
- Eliminar cualquier objeto del modelo aunque no sea su dueño.
- Ejecutar consultas.
- Crear tablas, índices y vistas, y asignarle a otro usuario como dueño.
- Ejecutar las sentencias de la base `COMMIT WORK` y `ROLLBACK WORK`.

Todo objeto de la base tiene un **dueño** (_owner_), que es su administrador
(puede dar permisos, crear vistas o índices sobre él, etc.). En algunas bases,
usando el dueño se pueden tener varios objetos del mismo tipo con el mismo
nombre: pueden existir las tablas `dba.cliente` y `rw.cliente`, que son
distintas, y por defecto `cliente` es `dba.cliente`.

```{tip} Consejo
"En mi opinión, que un objeto pertenezca a cualquier usuario que no sea `dbo`
es una pésima práctica" (Andy Warren, sobre SQL Server).
```

### 3.4. Usuarios y roles en Oracle

```sql
CREATE USER nombre_usuario
    IDENTIFIED { BY password | EXTERNALLY | GLOBALLY AS 'nombre_externo' }
    opciones;
```

donde las opciones pueden ser:

```txt
DEFAULT TABLESPACE tablespace
TEMPORARY TABLESPACE tablespace
QUOTA int {K | M} ON tablespace
QUOTA UNLIMITED ON tablespace
PROFILE nombre_perfil
PASSWORD EXPIRE
ACCOUNT {LOCK | UNLOCK}
```

Los privilegios se pueden agrupar en **roles**, que después se otorgan a los
usuarios:

```sql
CREATE ROLE programador;

GRANT privilegio_de_sistema TO { usuario | rol | PUBLIC }
    [IDENTIFIED BY password] [WITH ADMIN OPTION];

GRANT programador TO mi_usuario;
```

---

## 4. Seguridad

- **Autenticación:** el sistema es capaz de identificar al usuario y verificar
  que es quien dice ser. No es solo una cuestión de la base de datos (por
  ejemplo, Kerberos o certificados X.509).
- **Autorización:** para la red, para la aplicación, para un objeto
  determinado de la base (por ejemplo, usuarios y grupos de Windows, listas de
  control de acceso o ACL, permisos de acceso web, roles de COM+).
- **Encriptado:** en muchos SGBD se pueden definir campos encriptados.
- **Auditoría:** se registra qué usuario hizo qué cosa, a qué hora, y hasta
  desde qué máquina.

---

## 5. Preguntas de repaso

1. ¿Para qué usa principalmente los _logs_ (o bitácora) el SGBD?
2. Explicar y ejemplificar los siguientes conceptos: privacidad, seguridad,
   acceso, consistencia, integridad y recuperación.
3. Se estaban ejecutando simultáneamente tres transacciones independientes,
   $T_1$, $T_2$ y $T_3$, cuando se cayó el equipo:
   - $T_1$ llegó al `COMMIT`.
   - $T_2$ se interrumpió cuando solo había hecho lecturas.
   - $T_3$ llegó a escribir, pero no llegó al `COMMIT`.

   ¿Sobre qué transacciones se hizo _undo_, _redo_ o nada al levantar el
   equipo, con bitácora de actualización inmediata?

4. Suponer la siguiente situación en un SGBD:
   - a) El SGBD está funcionando (se están ejecutando varias transacciones).
   - b) Un corte de energía provoca la caída abrupta del SGBD.
   - c) Vuelve la energía y se vuelve a activar el SGBD.

   ¿Qué tareas hace el SGBD en el momento c) con respecto a las
   actualizaciones que se estaban haciendo en el momento b)?

5. ¿Qué son, para qué se usan y cómo funcionan los _logs_ de actualización
   diferida?
6. Si una transacción **no** tiene registrado el `COMMIT` en el _log_ y (por
   algún motivo) se paró el proceso, ¿qué valores (de los involucrados en la
   transacción) tiene la base en ese momento: los anteriores a la
   transacción, los nuevos, o no es posible asegurar ni lo uno ni lo otro?
   Justificar a) para actualización inmediata y b) para actualización
   diferida.
