# Nociones de Álgebra Relacional y Optimización

## 1. Introducción

El modelo relacional tiene dos formas equivalentes de expresar sus operaciones:

- El **álgebra relacional**, un lenguaje **procedural:** cada consulta se
  escribe como una secuencia de operaciones sobre relaciones, y esa secuencia
  determina (al menos conceptualmente) _cómo_ se calcula el resultado.
- El **cálculo relacional**, un lenguaje **declarativo** (no procedural): la
  consulta describe _qué_ se quiere obtener, sin indicar los pasos para
  calcularlo.

Ambos son formalismos matemáticos equivalentes en poder expresivo (todo lo que
se puede expresar en uno se puede expresar en el otro), y sirven como base
teórica de los lenguajes de consulta reales. SQL, en particular, es
fundamentalmente un lenguaje declarativo (más cercano al cálculo relacional en
su formulación), pero **internamente**, cuando un SGBD ejecuta una sentencia
SQL, la traduce a una secuencia de operaciones de álgebra relacional (un **plan
de ejecución**), que es, precisamente, lo que un **optimizador de consultas**
intenta elegir de la forma más eficiente posible. Por eso entender el álgebra
relacional ayuda a entender qué hace realmente el SGBD por debajo de un
`SELECT`, y por qué una misma consulta escrita de dos formas puede ejecutarse
con muy distinto rendimiento.

Todas las operaciones del álgebra relacional toman una o más relaciones como
entrada y devuelven **otra relación** como salida (es un álgebra **cerrada**).
Esto es lo que permite **componer** operaciones, anidando el resultado de una
como entrada de la siguiente.

Las operaciones **primitivas** son la selección, la proyección, el producto
cartesiano, la unión y la diferencia. Las demás (intersección, join natural,
theta-join y división) se pueden expresar en función de ellas.

---

## 2. Tareas del SGBD ante una instrucción del DML

Antes de ver el álgebra en detalle, conviene ubicar al optimizador entre los
demás componentes que intervienen cada vez que un usuario (directamente o a
través de un programa) ejecuta una sentencia del DML:

```mermaid
flowchart TD
    U[Usuario o programa] --> P[Parser]
    P --> O[Optimizador]
    O --> T[Transacción del usuario]
    T --> CC[Control de concurrencia]
    T --> REC[Recuperación]
    CC --- L[(Locks)]
    REC --- LG[(Logs)]
    REC --- M[(Mirror)]
    T --> B[Buffer en memoria]
    B --> MB[Manejador de buffer]
    MB --> IO[Manejador de I/O: archivos]
    IO --> D[("Datos del usuario, índices, estadísticas y datos del SGBD")]
```

- **Parser:** usa datos del SGBD (diccionario, usuarios, permisos, ...) para
  controlar la sintaxis, la existencia de tablas y campos, la coherencia de las
  comparaciones y los permisos.
- **Optimizador:** usa estadísticas (cantidad de tuplas por tabla, índices y
  tipos de índice que figuran en el diccionario, ...) y estrategias para
  acelerar la búsqueda. Es el tema central de este apunte.
- **Logs:** son "copias" de las transacciones de los usuarios. Se usan para la
  recuperación (automática y/o por programa), para mantener la consistencia
  de la base (ver [](./10-recuperacion-privacidad-y-seguridad.md)).
- **_Mirror_:** técnica que permite tener un "espejo" de la base en uso. Si
  hay un problema físico con la base, todos los usuarios se conectan al espejo
  de manera transparente, y luego desde allí y/o con los logs se recupera la
  original. Hoy se usa poco, porque existen soluciones generales (RAID).
- **_Locks_:** marcas (en la base, la tabla, la tupla o la página) que avisan a
  cada usuario que requiere ese recurso que hay otro usándolo. Pueden ser con
  permiso para compartir el recurso o de reserva exclusiva (y otros más
  complicados). Se mantienen en una tabla que se intenta tener en memoria (ver
  [](./09-transacciones-y-concurrencia.md)).
- **Manejador de _buffer_:** establece la estrategia para "descargar" el
  contenido del _buffer_ al disco (_checkpoints_, _buffer_ lleno, ...). Puede
  ser del sistema operativo, pero en general hoy es del SGBD.
- **Manejador de archivos (I/O):** decide dónde se ubican las tablas (y las
  bases) en el disco y administra el espacio. Puede ser del sistema operativo,
  pero en general hoy el SGBD maneja todo, excepto la escritura física, que es
  del I/O del sistema operativo.

El acceso a la base almacenada sigue siempre el mismo camino: el SGBD le pide
registros almacenados al **manejador de archivos**, este le pide la página
almacenada (de 1 K, 2 K, ...) al **manejador de disco**, que hace la operación
de E/S sobre la base almacenada; los datos leídos vuelven, en sentido inverso,
a un _buffer_ en memoria.

El optimizador puede trabajar en dos modos: **por reglas** (_Rule-Based
Optimizer_, RBO), aplicando transformaciones fijas, o **por costos**
(_Cost-Based Optimizer_, CBO), usando las estadísticas del diccionario. En
ambos casos produce un **plan de consulta** que se ejecuta y cuyo resultado
vuelve al usuario.

---

## 3. Operadores unarios (sobre una única relación)

### 3.1. Selección ($\sigma$)

Selecciona las **tuplas** (filas) de una relación que cumplen una condición,
sin modificar sus atributos (columnas).

$$
\sigma_{\text{condición}}(R)
$$

La condición puede contener:

- **Operandos:** constantes o nombres de atributos de $R$.
- **Operadores de comparación:** $<$, $\leq$, $=$, $\neq$, $\geq$, $>$.
- **Operadores lógicos:** $\land$ (AND), $\lor$ (OR) y $\lnot$ (NOT).
- **Agrupamientos** con paréntesis.

Ejemplo con los dueños de apellido `'Sanchez'`:

$$
\sigma_{\text{apellido = 'Sanchez'}}(\text{duenios})
$$

Equivalente en SQL:

```sql
SELECT d.*
FROM duenios AS d
WHERE d.apellido = 'Sanchez';
```

Otro ejemplo, sobre una tabla de préstamos:

| nro_prestamo | sucursal | importe |
| ------------ | -------- | ------- |
| P-11         | Córdoba  | 900     |
| P-14         | Centro   | 1500    |
| P-15         | Mendoza  | 1500    |
| P-16         | Mendoza  | 1300    |
| P-17         | Centro   | 1000    |
| P-23         | Misiones | 2000    |
| P-93         | Neuquén  | 500     |

$\sigma_{\text{sucursal = 'Mendoza'}}(\text{prestamos})$ devuelve:

| nro_prestamo | sucursal | importe |
| ------------ | -------- | ------- |
| P-15         | Mendoza  | 1500    |
| P-16         | Mendoza  | 1300    |

### 3.2. Proyección ($\pi$)

Selecciona **columnas** de una relación, descartando el resto, y elimina las
filas duplicadas que puedan resultar (porque el resultado del álgebra relacional
es siempre un _conjunto_ de tuplas). Los atributos de la lista tienen que ser
atributos de $R$.

$$
\pi_{\text{atributos}}(R)
$$

Ejemplo con los apellidos y nombres de los dueños, sin repetidos:

$$
\pi_{\text{apellido, nombre}}(\text{duenios})
$$

Equivalente en SQL:

```sql
SELECT DISTINCT
    d.apellido,
    d.nombre
FROM duenios AS d;
```

```{note} Nota
Esta es la razón formal por la que hace falta pedir `DISTINCT` de forma
explícita: SQL, a diferencia del álgebra relacional "pura", no elimina
duplicados por defecto (trabaja con multiconjuntos, por razones de eficiencia),
así que agregarlo es necesario para replicar el comportamiento de $\pi$.
```

Selección y proyección se combinan constantemente. Sobre
`dias_semana(vuelo_id, dia)`, "los vuelos programados para el lunes" es:

$$
\pi_{\text{vuelo\_id}}\big(\sigma_{\text{dia = 'Lunes'}}(\text{dias\_semana})\big)
$$

```sql
SELECT ds.vuelo_id
FROM dias_semana AS ds
WHERE ds.dia = 'Lunes';
```

### 3.3. Renombre ($\rho$)

Le da un nombre (a la relación completa y/o a sus atributos) al resultado de una
expresión, para poder referenciarlo o para poder combinarlo con otra relación
con nombres en conflicto (por ejemplo, en un autojoin).

$$
\rho_{S(B_1, \ldots, B_n)}(R)
$$

renombra la relación $R$ como $S$, y sus atributos como $B_1, \ldots, B_n$. Es
el equivalente formal del alias de tabla (`AS`).

---

## 4. Operadores de conjuntos

Estas operaciones provienen directamente de la teoría de conjuntos, y requieren
que las dos relaciones involucradas sean **compatibles respecto de la unión**
(_type compatible_): deben tener el mismo número de atributos, y los atributos
correspondientes deben tener el mismo dominio.

| Operación    | Notación   | Equivalente SQL    | Descripción                                    |
| ------------ | ---------- | ------------------ | ---------------------------------------------- |
| Unión        | $R \cup S$ | `UNION`            | Tuplas que están en $R$, en $S$, o en ambas.   |
| Intersección | $R \cap S$ | `INTERSECT`        | Tuplas que están en $R$ **y** en $S$ a la vez. |
| Diferencia   | $R - S$    | `MINUS` / `EXCEPT` | Tuplas que están en $R$ pero **no** en $S$.    |

La intersección no es primitiva: $R \cap S = R - (R - S)$.

Ejemplos sobre `dias_semana(vuelo_id, dia)`:

- Vuelos programados para el lunes, el martes, o ambos días (**unión**):

  $$
  \pi_{\text{vuelo\_id}}(\sigma_{\text{dia = 'Lunes'}}(\text{dias\_semana})) \ \cup\ \pi_{\text{vuelo\_id}}(\sigma_{\text{dia = 'Martes'}}(\text{dias\_semana}))
  $$

  ```sql
  SELECT ds.vuelo_id FROM dias_semana AS ds WHERE ds.dia = 'Lunes'
  UNION
  SELECT ds.vuelo_id FROM dias_semana AS ds WHERE ds.dia = 'Martes';
  -- o también: WHERE ds.dia = 'Lunes' OR ds.dia = 'Martes'
  ```

- Vuelos programados para el lunes **y** el martes (**intersección**): la
  misma expresión con $\cap$ en lugar de $\cup$.

- Vuelos del lunes que **no** están programados para el martes
  (**diferencia**):

  ```sql
  SELECT ds.vuelo_id
  FROM dias_semana AS ds
  WHERE ds.dia = 'Lunes'
    AND ds.vuelo_id NOT IN (
      SELECT ds2.vuelo_id
      FROM dias_semana AS ds2
      WHERE ds2.dia = 'Martes'
    );
  ```

Con el esquema de dueños, "los ítems comprados por Juana, o que tengan precio
mayor a 1000":

$$
\pi_{\text{item}}\big(\sigma_{\text{nombre = 'Juana'}}(\text{pertenencias} \bowtie \text{duenios})\big) \ \cup\ \pi_{\text{item}}\big(\sigma_{\text{precio > 1000}}(\text{listas})\big)
$$

Y con `MINUS` ("los dueños que no tienen antigüedades"):

$$
\pi_{\text{duenio\_id}}(\text{duenios}) - \pi_{\text{duenio\_id}}(\text{pertenencias})
$$

### 4.1. Producto cartesiano ($\times$)

A diferencia de las tres anteriores, el **producto cartesiano** no requiere que
las relaciones sean compatibles: combina **cada** tupla de $R$ con **cada**
tupla de $S$, sin ningún filtro. Si $R$ tiene $n$ tuplas y $S$ tiene $m$, el
resultado tiene $n \times m$ tuplas, con todos los atributos de ambas.

$$
R \times S
$$

Por sí solo casi nunca es útil: sirve como base para construir el `JOIN`,
combinándolo con una selección (ver más abajo), o para generar todas las
combinaciones posibles y después restarles las que existen. Por ejemplo, con
`clientes(cliente_id, ..., ciudad)`, `instancias_vuelo(vuelo_id, fecha, ...)`
y `reservas(vuelo_id, fecha, cliente_id, ...)`, "los clientes de Roswell que
**no** tienen reserva en el vuelo DL212 del 10/09/1998":

$$
\Big(\pi_{\text{cliente\_id}}(\sigma_{\text{ciudad = 'Roswell'}}(\text{clientes})) \times \pi_{\text{vuelo\_id, fecha}}(\sigma_{\text{vuelo\_id = 'DL212'} \land \text{fecha = 1998-09-10}}(\text{instancias\_vuelo}))\Big) - \pi_{\text{vuelo\_id, fecha, cliente\_id}}(\text{reservas})
$$

---

## 5. Join (combinación de relaciones)

### 5.1. Theta-join y equi-join

El **theta-join** ($\theta$-join) combina el producto cartesiano con una
selección, en un solo paso:

$$
R \bowtie_{\theta} S \ \equiv\ \sigma_{\theta}(R \times S)
$$

donde $\theta$ es cualquier condición de comparación entre atributos de $R$ y de
$S$ (los operadores son los mismos que en SQL). Cuando $\theta$ es
específicamente una igualdad, se lo llama **equi-join**. Este es exactamente el
mecanismo detrás de la "forma clásica" de `JOIN`:

```sql
SELECT
    d.apellido,
    d.nombre,
    p.item
FROM pertenencias AS p, duenios AS d
WHERE p.duenio_id = d.duenio_id;
```

es, en álgebra relacional:

$$
\pi_{\text{apellido, nombre, item}}\big(\sigma_{\text{p.duenio\_id = d.duenio\_id}}(\text{pertenencias} \times \text{duenios})\big)
$$

es decir: producto cartesiano (todas las combinaciones posibles) seguido de una
selección que descarta las combinaciones donde los `duenio_id` no coinciden, y
eso es, precisamente, lo que hace un equi-join.

### 5.2. Join natural ($\bowtie$)

El **join natural** es un equi-join "automático": compara por igualdad todos los
atributos que $R$ y $S$ tienen en común (por nombre), y además **elimina las
columnas duplicadas** del resultado (a diferencia del equi-join genérico, que
las conserva a ambas).

$$
R \bowtie S
$$

Es el que corresponde a la forma con `JOIN` explícito (sin repetir la condición
dos veces) cuando los nombres de columna coinciden:

```sql
SELECT
    d.apellido,
    d.nombre,
    p.item
FROM pertenencias AS p
JOIN duenios AS d
    ON p.duenio_id = d.duenio_id;
```

Por ejemplo, la información completa de todas las instancias de vuelo, junto
con el día de la semana en que opera cada vuelo, es
$\text{dias\_semana} \bowtie \text{instancias\_vuelo}$, que con operadores
primitivos se escribe:

$$
\pi_{\text{iv.vuelo\_id, fecha, dia, asientos\_disponibles}}\big(\sigma_{\text{iv.vuelo\_id = ds.vuelo\_id}}(\text{instancias\_vuelo} \times \text{dias\_semana})\big)
$$

### 5.3. Outer joins en álgebra relacional

Los `LEFT JOIN`, `RIGHT JOIN` y `FULL JOIN` tienen su propia notación en álgebra
relacional extendida:

| SQL          | Álgebra relacional | Conserva sin pareja a...                                       |
| ------------ | ------------------ | -------------------------------------------------------------- |
| `LEFT JOIN`  | `R ⟕ S`            | las tuplas de $R$ (rellenando con `NULL` los atributos de $S$) |
| `RIGHT JOIN` | `R ⟖ S`            | las tuplas de $S$ (rellenando con `NULL` los atributos de $R$) |
| `FULL JOIN`  | `R ⟗ S`            | las tuplas de ambos lados                                      |

### 5.4. División ($\div$)

La **división** es un operador derivado, menos frecuente que los anteriores,
pero clásico en los cursos de álgebra relacional porque no tiene una traducción
directa y simple a SQL. Responde a consultas del tipo "encontrar las entidades
de $R$ asociadas con **todos** los valores de $S$" (una cuantificación
universal).

Por ejemplo, "los clientes que tienen reservas en **todas** las instancias de
vuelo":

$$
\pi_{\text{vuelo\_id, fecha, cliente\_id}}(\text{reservas}) \div \pi_{\text{vuelo\_id, fecha}}(\text{instancias\_vuelo})
$$

O, sobre `pertenencias(duenio_id, item)` y una relación `todos_los_items(item)`,
"los dueños que tienen **todos** los ítems del negocio":

$$
\pi_{\text{duenio\_id, item}}(\text{pertenencias}) \div \text{todos\_los\_items}
$$

En SQL, este tipo de consulta se suele resolver con una doble negación (`NOT
EXISTS` anidado dos veces): "no existe ningún ítem que el dueño **no** tenga".

---

(reglas-algebra-relacional)=

## 6. Reglas de equivalencia del álgebra relacional

Estas reglas permiten transformar una expresión en otra **equivalente** (con el
mismo resultado). Son las que usa el optimizador en la primera etapa de la
optimización (ver la sección 8.3).

| Regla | Nombre                                  | Equivalencia                                                                                                                      |
| ----- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| R1    | Conmutatividad                          | $R \times S \equiv S \times R$; $\ R \bowtie S \equiv S \bowtie R$                                                                |
| R2    | Asociatividad                           | $(R \times S) \times T \equiv R \times (S \times T)$; $\ (R \bowtie S) \bowtie T \equiv R \bowtie (S \bowtie T)$                  |
| R3    | Cascada de proyecciones                 | $\pi_{L_1}(\pi_{L_2}(\ldots \pi_{L_n}(R))) \equiv \pi_{L_1}(R)$                                                                   |
| R4    | Cascada de selecciones                  | $\sigma_{F_1}(\sigma_{F_2}(R)) \equiv \sigma_{F_1 \land F_2}(R) \equiv \sigma_{F_2}(\sigma_{F_1}(R))$                             |
| R5    | Conmutatividad de $\sigma$ con $\pi$    | $\pi_{A_1..A_n}(\sigma_c(R)) \equiv \sigma_c(\pi_{A_1..A_n}(R))$, si $c$ solo usa atributos $A_1..A_n$                            |
| R6    | Conmutatividad de $\sigma$ con $\times$ | $\sigma_c(R \times S) \equiv \sigma_c(R) \times S$, si $c$ solo usa atributos de $R$                                              |
| R7    | Conmutatividad de $\sigma$ con $\cup$   | $\sigma_F(R \cup S) \equiv \sigma_F(R) \cup \sigma_F(S)$                                                                          |
| R8    | Conmutatividad de $\sigma$ con $-$      | $\sigma_F(R - S) \equiv \sigma_F(R) - \sigma_F(S)$                                                                                |
| R9    | Conmutatividad de $\pi$ con $\times$    | $\pi_{A_1..A_n}(R \times S) \equiv \pi_{B_1..B_m}(R) \times \pi_{C_1..C_k}(S)$, donde los $B_i$ son de $R$ y los $C_j$ son de $S$ |
| R10   | Conmutatividad de $\pi$ con $\cup$      | $\pi_{A_1..A_n}(R \cup S) \equiv \pi_{A_1..A_n}(R) \cup \pi_{A_1..A_n}(S)$                                                        |

Algunos casos particulares importantes:

- **R5**, si $c$ involucra atributos $B_1, \ldots, B_m$ que **no** están entre
  $A_1, \ldots, A_n$:
  $\pi_{A_1..A_n}(\sigma_c(R)) \equiv \pi_{A_1..A_n}(\sigma_c(\pi_{A_1..A_n, B_1..B_m}(R)))$.
- **R6**, si $c \equiv c_1 \land c_2$, con $c_1$ sobre atributos de $R$ y $c_2$
  sobre atributos de $S$: $\sigma_c(R \times S) \equiv \sigma_{c_1}(R) \times \sigma_{c_2}(S)$.
  Si en cambio $c_1$ usa solo atributos de $R$ pero $c_2$ usa atributos de
  ambas: $\sigma_c(R \times S) \equiv \sigma_{c_2}(\sigma_{c_1}(R) \times S)$.

---

## 7. De SQL al árbol de consultas

Cuando el SGBD recibe una sentencia SQL, el **compilador/procesador de
consultas** la traduce a una expresión de álgebra relacional, y esa expresión se
representa internamente como un **árbol de consultas** (_query tree_, o árbol
sintáctico abstracto): los nodos hoja son las relaciones (tablas) involucradas,
los nodos internos son operadores del álgebra relacional, y la raíz representa
el resultado final. Evaluar el árbol de abajo hacia arriba (hoja por hoja) es,
en esencia, ejecutar la consulta.

Por ejemplo, la consulta "los nombres de los que tienen sillas, ordenados":

```sql
SELECT d.nombre
FROM pertenencias AS p, duenios AS d
WHERE p.duenio_id = d.duenio_id AND p.item = 'Silla'
ORDER BY d.nombre ASC;
```

se puede representar, de forma directa (sin optimizar todavía), como:

```mermaid
flowchart TD
    Nombre["π nombre"] --> Sel["σ p.duenio_id = d.duenio_id AND p.item = 'Silla'"]
    Sel --> Prod["× (producto cartesiano)"]
    Prod --> Pertenencias[("pertenencias")]
    Prod --> duenios[("duenios")]
```

Un mismo resultado final se puede obtener con **muchos** árboles de consulta
distintos, es decir, muchas secuencias distintas de operaciones de álgebra
relacional, y ahí es donde entra la optimización.

---

(optimizacion-de-consultas)=

## 8. Optimización de consultas

### 8.1. ¿Por qué hace falta optimizar?

SQL es un lenguaje **no procedural:** quien escribe la consulta dice _qué_
quiere, no _cómo_ obtenerlo. Eso es cómodo para quien programa, pero significa
que es el SGBD quien tiene que decidir, en tiempo de ejecución, **cómo** va a
calcular el resultado, y esa decisión puede tener un impacto enorme en el
rendimiento, sobre todo cuando las tablas son grandes y el costo dominante es
el de acceso a disco (E/S).

**Ejemplo.** Sean `s(snombre, s_id, ...)` una tabla de proveedores,
`partes(..., p_id, ...)` una tabla de partes, y `sp(s_id, p_id)` la relación
entre los proveedores y las partes que venden. "Listar los nombres de los
proveedores que suministran la parte P2":

```sql
SELECT DISTINCT s.snombre
FROM s, sp
WHERE s.s_id = sp.s_id AND sp.p_id = 'P2';
```

Supongamos que `s` tiene 100 proveedores, y `sp` tiene 10 000 tuplas, de las
cuales solo 50 son de la parte P2.

**Estrategia I: ejecutar la consulta sin optimizar.**

1. Calcular el producto cartesiano de `s` y `sp`: leer 100 veces cada una de
   las 10 000 tuplas de `sp` (una vez por cada proveedor), lo que da
   **1 000 000 de tuplas**. Si eso no entra en memoria, hay que grabarlo en
   disco (1 000 000 de grabaciones).
2. Restringir el resultado según el `WHERE`: volver a leer el millón de
   tuplas, para quedarse con 50 (que se supone que entran en memoria).
3. Proyectar sobre `snombre` (un máximo de 50 tuplas).

**Estrategia II: ejecutar la consulta optimizando.** Produce el mismo
resultado, pero es mucho más eficiente:

1. Restringir `sp` a las tuplas de la parte P2: leer 10 000 tuplas, y quedarse
   con 50 (que entran en memoria).
2. Reunir ese resultado con `s` según `s_id`: leer solo 100 tuplas, y obtener 50.
3. Proyectar sobre `snombre`, igual que antes.

### 8.2. Etapas de la optimización

1. **Traducir** la consulta a una representación interna (árbol de consulta),
   usando álgebra relacional.
2. **Convertirla a una forma canónica** (simplificarla), usando las reglas del
   álgebra relacional.
3. **Elegir procedimientos candidatos de bajo nivel** para cada operación
   (cálculo de costos).
4. **Generar planes de consulta y elegir el más económico** (cálculo de
   costos).

Los pasos 1 y 2 forman la **primera etapa** (optimización algebraica), y los
pasos 3 y 4 la **segunda etapa** (optimización por costos). Para hacer todo
esto, el optimizador se apoya en las **estadísticas**, la **información de los
índices**, la **manipulación algebraica** y distintas **estrategias de join**
(_nested loops_, _sort-merge_, basadas en índices, _hashing_).

### 8.3. Primera etapa: heurísticas de optimización algebraica

Un **optimizador de consultas** aplica un conjunto de reglas de transformación
(las de la [sección 6](#reglas-algebra-relacional)) que producen árboles de
consulta **equivalentes** (mismo resultado) pero más baratos de evaluar. Las
heurísticas más conocidas:

- **Empujar las selecciones hacia las hojas ("_push down selections_"):**
  Aplicar cada $\sigma$ lo antes posible, sobre la relación base, en lugar de
  dejarla para el final. Cuantas menos filas "sobrevivan" desde temprano, menos
  trabajo hace falta después.
- **Empujar las proyecciones hacia las hojas:** Quedarse solo con las columnas
  que hacen falta lo antes posible, para reducir el tamaño de las tuplas que
  circulan por el resto del árbol.
- **Reemplazar producto cartesiano + selección por un JOIN:** Un
  $\sigma_\theta(R \times S)$ es equivalente a $R \bowtie_\theta S$, pero un
  SGBD puede evaluar un JOIN con algoritmos mucho más eficientes que "producto
  cartesiano completo y después filtrar" (por ejemplo, _hash join_ o _merge
  join_, que ni siquiera llegan a generar todas las combinaciones posibles).
- **Elegir un buen orden de evaluación de los JOINs**, cuando hay más de dos
  tablas: el resultado final es el mismo sin importar el orden (el JOIN es
  asociativo y conmutativo), pero el tamaño de los resultados **intermedios**
  puede variar muchísimo según qué se combine primero.
- **Usar índices** cuando existan y la condición lo permita (por ejemplo, una
  igualdad sobre una columna indexada), en lugar de recorrer la tabla entera
  (_full scan_).

Aplicando estas heurísticas, el árbol de la sección 7 se reescribe como:

```mermaid
flowchart TD
    Nombre["π nombre"] --> Join["⋈ duenio_id = duenio_id"]
    Join --> SelPertenencias["σ item = 'Silla'"]
    Join --> duenios[("duenios")]
    SelPertenencias --> Pertenencias[("pertenencias")]
```

Acá la selección `item = 'Silla'` ya se aplicó sobre `pertenencias` antes de
combinarla con `duenios`, así que el JOIN solo tiene que procesar las filas de
`pertenencias` que efectivamente corresponden a sillas, normalmente muchas menos
que la tabla completa.

#### Ejemplo 1: proveedores de la parte P2

La consulta de la sección 8.1 se traduce como
$\pi_{\text{snombre}}(\sigma_{\text{p\_id = 'P2'}}(s \bowtie sp))$. Llevada a
forma canónica, la selección baja hasta `sp`
($\pi_{\text{snombre}}(s \bowtie \sigma_{\text{p\_id = 'P2'}}(sp))$), y
empujando también las proyecciones queda:

$$
\pi_{\text{snombre}}\Big(\pi_{\text{snombre, s\_id}}(s) \bowtie \pi_{\text{s\_id}}\big(\sigma_{\text{p\_id = 'P2'}}(sp)\big)\Big)
$$

```mermaid
flowchart LR
    subgraph A["1. Traducción directa"]
        direction TB
        A1["π snombre"] --> A2["σ sp.p_id = 'P2'"] --> A3["⋈ s.s_id = sp.s_id"]
        A3 --> A4[(s)]
        A3 --> A5[(sp)]
    end
    subgraph B["2. Forma canónica"]
        direction TB
        B1["π snombre"] --> B2["⋈ s.s_id = sp.s_id"]
        B2 --> B3[(s)]
        B2 --> B4["σ sp.p_id = 'P2'"] --> B5[(sp)]
    end
    subgraph C["3. Proyecciones empujadas"]
        direction TB
        C1["π snombre"] --> C2["⋈ s.s_id = sp.s_id"]
        C2 --> C3["π s.s_id, snombre"] --> C4[(s)]
        C2 --> C5["π sp.s_id"] --> C6["σ sp.p_id = 'P2'"] --> C7[(sp)]
    end
    A --> B --> C
```

#### Ejemplo 2: consulta sobre una vista

Sean `libros(titulo, autor, editorial, nro_libro)`,
`socios(nombre, direccion, telefono, nro_carnet)` y
`prestamos(nro_libro, nro_carnet, fecha)`, y la vista:

$$
\text{vprestamos} = \pi_{c}(\text{libros} \bowtie \text{prestamos} \bowtie \text{socios})
$$

con $c$ = `titulo, autor, editorial, nro_libro, nombre, direccion, ciudad,
nro_carnet, fecha`. La consulta:

```sql
SELECT v.titulo
FROM vprestamos AS v
WHERE v.fecha < '1993-01-01';
```

se traduce como $\pi_{\text{titulo}}(\sigma_{\text{fecha < 1993-01-01}}(\text{vprestamos}))$.
Reemplazando la vista por su definición, y el join por un producto cartesiano
seguido de la selección $f$ = `p.nro_carnet = s.nro_carnet AND p.nro_libro =
l.nro_libro`, el árbol inicial es:

```mermaid
flowchart TD
    T["π titulo"] --> F["σ fecha < 1993-01-01"] --> C["π c"] --> SF["σ f"] --> X2["×"]
    X2 --> X1["×"]
    X2 --> L[(libros)]
    X1 --> P[(prestamos)]
    X1 --> S[(socios)]
```

Sobre ese árbol se aplican, en orden:

1. **R4 y R6:** como `fecha` es un atributo de `prestamos`, la selección
   `fecha < 1993-01-01` se puede bajar hasta esa tabla. Además, $f$ se separa
   en $f_1$ = `p.nro_carnet = s.nro_carnet` y $f_2$ = `p.nro_libro =
l.nro_libro`, y cada parte baja hasta el producto cartesiano donde ya están
   presentes sus atributos: en lugar de `libros × prestamos × socios` se
   resuelve `(prestamos ⋈ socios) ⋈ libros`.
2. **R3:** la cascada de proyecciones $\pi_{\text{titulo}}(\ldots \pi_c(\ldots))$
   se reduce a $\pi_{\text{titulo}}$.
3. **R5 y R9:** las proyecciones se empujan hacia las hojas, de modo que de cada
   tabla se tomen solamente los campos que se usan en cada paso.

El árbol final es:

```mermaid
flowchart TD
    T["π titulo"] --> J2["⋈ l.nro_libro = p.nro_libro"]
    J2 --> PL["π p.nro_libro"] --> J1["⋈ s.nro_carnet = p.nro_carnet"]
    J2 --> PB["π l.nro_libro, titulo"] --> L[(libros)]
    J1 --> PP["π p.nro_carnet, p.nro_libro"] --> SEL["σ fecha < 1993-01-01"] --> P[(prestamos)]
    J1 --> PS["π s.nro_carnet"] --> S[(socios)]
```

y su "traducción" a SQL, paso a paso, es:

```sql
-- (1) rama izquierda
-- a = SELECT nro_libro, nro_carnet FROM prestamos WHERE fecha < '1993-01-01'
-- b = SELECT nro_carnet FROM socios
-- t1 = SELECT a.nro_libro FROM a, b WHERE a.nro_carnet = b.nro_carnet

-- (2) rama derecha
-- t2 = SELECT titulo, nro_libro FROM libros

-- resultado
SELECT t2.titulo
FROM t1, t2
WHERE t1.nro_libro = t2.nro_libro;
```

### 8.4. Optimización basada en costos

Además de las heurísticas anteriores (que reescriben el árbol siguiendo reglas
fijas, sin mirar los datos), los SGBD modernos usan **optimizadores basados en
costos:** a partir de las estadísticas que mantiene el catálogo del sistema
(cantidad de filas por tabla, distribución de valores, índices existentes), el
optimizador estima el costo de **varios** planes de ejecución alternativos
(equivalentes entre sí) y elige el más barato antes de ejecutar la consulta. Es
exactamente la misma idea que "vigilancia del rendimiento" mencionada como
utilería del SGBD, pero aplicada de forma automática, consulta por consulta.
Para entender cómo se estiman esos costos hace falta hablar primero de índices.

---

## 9. Índices

### 9.1. ¿Por qué preocuparse?

- El tiempo de acceso a disco es del orden de 0,01 a 0,03 segundos, mientras
  que el de acceso a memoria es del orden de 0,000001 a 0,000003 segundos
  (valores de referencia de hace unos años).
- Las bases de datos están **limitadas por la E/S**, y la relación entre esos
  dos tiempos no va a mejorar rápidamente.

**Los índices ayudan a reducir la E/S.**

### 9.2. Tipos de índice

- **Cluster vs. no cluster.** En un **índice cluster**, las filas de la tabla
  están almacenadas físicamente en el mismo orden que la clave del índice (las
  hojas del árbol contienen o apuntan a bloques de filas consecutivas). En uno
  **no cluster**, el índice está ordenado pero las filas no: cada entrada
  apunta a una fila que puede estar en cualquier bloque. Una tabla puede tener
  a lo sumo un índice cluster.
- **Primarios y secundarios.**

### 9.3. Costo de E/S de una búsqueda

| Organización                | Costo (accesos a disco) |
| --------------------------- | ----------------------- |
| _Heap_ (sin orden)          | $N/2$                   |
| Archivo ordenado            | $\log_2 N$              |
| Índice de un nivel          | $\log_2 n + 1$          |
| Índice multinivel; árbol B+ | $\log_{fanout} n + 1$   |
| _Hashing_                   | 2 a 3                   |

---

## 10. Segunda etapa: cálculo del costo de una consulta

En todo lo que sigue se asume un esquema interno homogéneo (cada tabla es un
archivo) y se mide el costo en **cantidad de accesos a disco** (bloques
leídos), ignorando, salvo que se diga otra cosa, el costo de escribir el
resultado.

### 10.1. Costos en una tabla

Para una consulta `SELECT * FROM r WHERE a @ cte`, donde `@` es cualquier
comparación (`=`, `>`, `<`, `<>`, ...), sean:

- $T$: cantidad de tuplas de $r$.
- $B$: cantidad de bloques necesarios para contener toda $r$.
- $I_A = V(A, r)$: cantidad de valores distintos del atributo $A$ en $r$.

| Situación                                 | Costo   |
| ----------------------------------------- | ------- |
| Sin índice (leer todo $r$)                | $B$     |
| Con índice sobre otro atributo            | $B$     |
| Con índice cluster sobre otro atributo    | $B$     |
| Con índice sobre $A$ y `@` es `<` o `>`   | $T/2$   |
| Con índice sobre $A$ y `@` es `=`         | $T/I_A$ |
| Con índice cluster sobre $A$ y `@` es `=` | $B/I_A$ |

```{note} Nota
Recordar que en las hojas del árbol de consulta hay una sola tabla: estos
costos son los de acceder a cada hoja.
```

**Ejemplo 1.** `SELECT a FROM r WHERE a = 0 AND b = 1 AND c > 2 AND d = 3`,
con $T = 10\,000$ y $B = 500$ (entran 20 tuplas por bloque); $I_A = 50$ y $A$
es índice cluster; $I_B = 10$, $I_C = 20$, $I_D = 100$, y $B$, $C$, $D$ son
índices no cluster.

- **Usando $A$:** $B/I_A = 500/50 = 10$ accesos (más los de leer el índice).
  En detalle:
  1. Leer el índice: $n$ accesos para recorrer la rama del árbol que lleva a
     `a = 0`, donde $n$ es la profundidad del árbol (dato que está en el
     catálogo, y que es pequeño si el índice está bien elegido).
  2. Buscar las filas que cumplen `a = 0`: como hay 50 valores distintos y el
     SGBD asume distribución uniforme, estima $10\,000 / 50 = 200$ filas; como
     $A$ es cluster, cada bloque leído trae 20 de esas filas, así que alcanzan
     10 accesos.
  3. Las demás condiciones se filtran en memoria, sobre las filas ya leídas.
- **Usando $B$:** $T/I_B = 10\,000/10 = 1000$ accesos. Es **peor** que leer la
  tabla entera (500) y filtrar, así que no conviene usar ese índice.
- **Usando $D$:** $T/I_D = 10\,000/100 = 100$ accesos.
- **Usando $C$:** $T/2 = 5000$ accesos (también peor que recorrer la tabla).

La mejor estrategia es usar el índice cluster sobre $A$.

**Ejemplo 2.** `SELECT nro FROM lineas WHERE cant > 5 AND item = 'B'`, donde
`nro` es índice cluster e `item` y `cant` son índices no cluster;
$T = 1000$, $B = 100$ (factor de bloqueo 10) y hay 50 valores distintos de
`item`. Las condiciones (SARGs) son `{cant > 5, item = 'B'}`; ninguna involucra
un índice cluster, y `cant > 5` es peor que `item = 'B'` porque una es con `>`
y la otra con `=`:

- Leer toda la tabla: 100 accesos.
- Usar `cant`: $1000/2 = 500$ accesos.
- Usar `item`: $1000/50 = 20$ accesos. **Es la mejor opción.**

#### SARGs (_search arguments_)

Ante un `WHERE` compuesto, las estrategias posibles son:

1. Leer toda la tabla y elegir en memoria las tuplas que cumplen las
   condiciones.
2. Dividir la condición en condiciones unidas por `AND` (cada una es un
   **SARG**, _search argument_), elegir la que sea de la forma `atributo =
cte` con índice cluster, y filtrar en memoria por las demás. Si no hay una
   así, elegir entre los SARGs según los costos de la tabla anterior.
3. Si hay dos condiciones `atributo = cte` y ambos atributos son índices no
   cluster, leer los dos índices, resolver la condición sobre los índices, y
   acceder solo a las tuplas resultantes, filtrando después por las demás
   condiciones.

No toda condición sirve como argumento de búsqueda:

| Tipo              | Condiciones                                                                                                             |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **_Sargable_**    | De inclusión: `=`, `>`, `>=`, `<`, `<=`, `BETWEEN`, y algunos `LIKE` como `LIKE 'literal%'`                             |
| **No _sargable_** | De exclusión: `<>`, `!=`, `!>`, `!<`, `NOT EXISTS`, `NOT IN`, `NOT LIKE`, `OR`, y algunos `LIKE` como `LIKE '%literal'` |

| Predicados _sargables_                     | Predicados no _sargables_                   |
| ------------------------------------------ | ------------------------------------------- |
| `apellido = 'Clark' AND nombre = 'Steve'`  | `apellido <> 'Clark' AND nombre = 'Steve'`  |
| `apellido = 'Clark' AND nombre <> 'Steve'` | `apellido LIKE '%ar%' AND nombre = 'Steve'` |
| `apellido = 'Clark'`                       | `nombre = 'Steve'`                          |
| `apellido LIKE 'Cl%'`                      |                                             |

(En este ejemplo se asume un índice compuesto por `(apellido, nombre)`: por
eso `nombre = 'Steve'` solo, sin condición sobre `apellido`, no lo puede usar;
ver [](#indices-compuestos).)

### 10.2. Producto cartesiano

Sean $n_A$ y $n_B$ las cantidades de registros de $A$ y $B$, $b_A$ y $b_B$ la
cantidad de registros que entran en un bloque, y $m$ la cantidad de bloques
del _buffer_. Para calcular $A \times B$ se llena el _buffer_ con todos los
bloques posibles de una tabla, dejando lugar para un bloque entero de la otra:

- Para cargar todo $A$ hay que leer $n_A / b_A$ bloques.
- Cada vez que se lee un bloque de $A$, el resto del _buffer_ ($m - 1$ bloques)
  se usa para leer $B$, así que $B$ se recorre $n_B / ((m-1)\, b_B)$ veces.

$$
\text{accesos} = \frac{n_A}{b_A} + \frac{n_A}{b_A} \cdot \frac{n_B}{(m-1)\, b_B}
$$

Con $n_A = n_B = 10\,000$, $b_A = b_B = 5$ y $m = 100$, el cálculo da
aproximadamente **42 000 accesos**. Con un acceso a disco de 30 ms, ¡la
consulta tarda unos **21 minutos**!

Pero si en lugar del producto cartesiano se hace la consulta
`SELECT a1 FROM a, b WHERE a.a2 = b.b1 AND b.b2 = 99`, aplicando las
transformaciones del árbol queda
$\pi_{a1}(A \bowtie_{a2 = b1} \sigma_{b2 = 99}(B))$:

- Para obtener $\sigma_{b2 = 99}(B)$ se recorre $B$ a lo sumo una vez
  ($n_B / b_B = 2000$ bloques).
- Si lo seleccionado entra en el _buffer_, se deja ahí y se carga $A$ (2000
  lecturas más), tomando las filas que cumplen la condición de join. En total,
  **4000 accesos**; serían 8000 si el primer resultado necesitara dos cargas
  del _buffer_, 12 000 si necesitara tres, etc. Sin considerar índices, menos
  de 10 000.
- Con un índice sobre `b2` no hace falta recorrer todo $B$; y con un índice
  sobre la columna de join de $A$ solo se buscan las filas de $A$ que cumplen
  la condición. Así se puede llegar a muchísimas menos lecturas.

**Resumen.** Sean $U$ la cantidad de bloques que hay que escribir para guardar
el resultado y $M$ la cantidad de bloques del _buffer_. Por cada tupla de $R$
se leen todas las de $S$ y se escribe $t_r t_s$:

- Si alguna de las dos tablas entra entera en el _buffer_: $[B_r + B_s] + U$.
- Si ninguna entra ($M < B_r$ y $M < B_s$), y $S$ es la que se lee por partes
  de $M - 1$ bloques: $[B_s + B_r \cdot B_s / (M - 1)] + U$.

**Ejemplo.** $R$ con 10 000 tuplas y $S$ con 2000; en cada bloque entran 20
tuplas de $R$ o 100 de $S$, así que $B_r = 500$ y $B_s = 20$.

- Con $M = 11$ ninguna tabla entra entera: se divide una en partes de 10
  bloques y se lee la otra en el bloque restante.
  - Partiendo $R$: $B_r + B_s \cdot B_r / 10 = 500 + 20 \cdot 50 = 1500$.
  - Partiendo $S$: $B_s + B_r \cdot B_s / 10 = 20 + 500 \cdot 2 = 1020$.
- Con $M = 101$, $S$ entra entera en el _buffer_ y la lectura cuesta
  $B_s + B_r = 520$.

Conviene que la tabla que se carga por partes en el _buffer_ (la "externa")
sea la más chica.

### 10.3. Join

Para los ejemplos de esta sección se usa el esquema:

- `viajeros(sid, snombre, rating, edad)`: cada tupla ocupa 50 bytes; 80 tuplas
  por página; 500 páginas.
- `reservas(sid, bid, dia, rnombre)`: cada tupla ocupa 40 bytes; 100 tuplas
  por página; 1000 páginas.

y la consulta (un _equality join_ de una columna, muy habitual; ¡no olvidar en
SQL las condiciones de `JOIN`!):

```sql
SELECT *
FROM reservas AS r, viajeros AS s
WHERE r.sid = s.sid;
```

En álgebra es $R \bowtie S$. Como $R \times S$ es enorme, calcularlo y después
seleccionar es ineficiente. Se asumen $M$ páginas en $R$ con $p_R$ tuplas por
página, y $N$ páginas en $S$ con $p_S$ tuplas por página; la métrica de costo
es la cantidad de E/S, ignorando la escritura del resultado.

#### Block nested loops

Se usa una página del _buffer_ para recorrer la tabla "interna" $S$, otra como
_buffer_ de salida, y todas las restantes para contener un **bloque** de la
tabla "externa" $R$. Por cada par de tuplas que coinciden ($r$ en el bloque de
$R$, $s$ en la página de $S$) se agrega $\langle r, s \rangle$ al resultado;
después se lee el próximo bloque de $R$, se vuelve a recorrer $S$, etc.

$$
\text{costo} = \text{páginas de la externa} + \#\text{bloques de la externa} \cdot \text{páginas de la interna}
$$

donde $\#\text{bloques de la externa} = \lceil \text{páginas de la externa} / \text{tamaño del bloque} \rceil$.

- Con `reservas` como externa, en bloques de 100 páginas: recorrer `reservas`
  cuesta 1000 E/S, en 10 bloques; por cada bloque se recorre `viajeros`
  (10 · 500 E/S). Total: $1000 + 5000 = 6000$. Si solo hubiera lugar para 90
  páginas de `reservas`, habría que recorrer `viajeros` 12 veces.
- Con `viajeros` como externa, en bloques de 100 páginas: recorrer `viajeros`
  cuesta 500 E/S, en 5 bloques; por cada bloque se recorre `reservas`
  (5 · 1000 E/S). Total: $500 + 5000 = 5500$.

Considerando lecturas secuenciales, puede ser mejor dividir el _buffer_ entre
$R$ y $S$ por igual.

#### Index nested loops

```txt
para cada tupla r en R:
    para cada tupla s en S tal que r.i = s.j:
        agregar <r, s> al resultado
```

Si hay un índice sobre la columna de join de una de las relaciones (por
ejemplo $S$), conviene que esa sea la "interna", y usar el índice:

$$
\text{costo} = M + (M \cdot p_R) \cdot \text{costo de encontrar las tuplas de } S \text{ con el índice}
$$

Por cada tupla de $R$, el costo de consultar el índice de $S$ es
aproximadamente 1,2 para un índice _hash_ y de 2 a 4 para un árbol B+. El costo
de encontrar después las tuplas de $S$ depende de si el índice es cluster
(alrededor de 1 E/S, según el factor de bloqueo y la selectividad) o no (más
de 1 E/S, en el extremo una por cada tupla seleccionada).

#### Sort-merge join

Se **ordenan** las dos tablas por el atributo de join, y después se recorren
en paralelo ("_merge_"), avanzando por la que tenga el valor más chico. Como
quedan ordenadas, cada una se lee una sola vez:

$$
\text{costo} = M \log M + N \log N + (M + N)
$$

El recorrido, $M + N$, puede llegar a ser $M \cdot N$ en el peor caso (muchos
valores repetidos en la columna de join). Con 35, 100 o 300 páginas de
_buffer_, `reservas` y `viajeros` se pueden ordenar en dos pasadas, y el costo
total del join es **7500** (frente a 2500 a 15 000 E/S de _block nested
loops_, según el _buffer_).

Otra forma de escribir lo mismo (estrategia **_sort-join_**) es separando cada
costo:

- Ordenar: $2 B_r \log_M B_r + 2 B_s \log_M B_s$.
- Leer: $B_r + B_s$.
- Escribir: $U$.

Otras estrategias: si hay un índice sobre el atributo de join $B$ en $S$, se
lee un bloque de $r$ y, por cada tupla, se toma el valor de $B$ y se lee $S$
por índice; si hay índice cluster sobre $B$ en las dos tablas, para cada valor
de $B$ se seleccionan las filas de $r$ y de $s$ por índice.

#### Ejemplo comparativo

Sean `proyectos(nombre_proyecto, lider_proyecto, ...)` con 250 filas y factor de
bloqueo 50 (5 bloques), y `asignaciones(empleado_id, nombre_proyecto, desde,
...)` con 50 000 filas y factor de bloqueo 100 (500 bloques), con bloques del
mismo tamaño:

```sql
SELECT
    p.nombre_proyecto,
    p.lider_proyecto,
    a.empleado_id
FROM proyectos AS p
JOIN asignaciones AS a
    ON p.nombre_proyecto = a.nombre_proyecto;
```

| Estrategia                                              | Cálculo                                                     | Accesos |
| ------------------------------------------------------- | ----------------------------------------------------------- | ------- |
| _Nested loop_, `asignaciones` externa, **por registro** | $500 + 50\,000 \cdot 5$                                     | 250 500 |
| _Nested loop_, `proyectos` externa, **por registro**    | $5 + 250 \cdot 500$                                         | 125 005 |
| _Merge join_, ambas ya ordenadas por `nombre_proyecto`  | $500 + 5$                                                   | 505     |
| _Merge join_, solo `proyectos` ordenada                 | $50\,000 \cdot \log_2 50\,000 / 100 + 500 + 5 = 8000 + 505$ | 8505    |
| _Merge join_, ninguna ordenada                          | $8000 + 250 \cdot \log_2 250 / 50 + 505 = 8000 + 40 + 505$  | 8545    |
| _Nested loop_, `asignaciones` externa, **por bloque**   | $500 + 500 \cdot 5$                                         | 3000    |
| _Nested loop_, `proyectos` externa, **por bloque**      | $5 + 5 \cdot 500$                                           | 2505    |

Conclusiones:

- Leyendo por registro, aun si ninguna tabla está ordenada, _merge join_ es
  mucho más barato que _nested loop_. Lo más significativo es que ambas ya
  estén ordenadas, que es el caso en que esa columna es índice cluster en las
  dos tablas.
- Si por cada **bloque** de la tabla externa se lee toda la otra (con al menos
  dos bloques de _buffer_), _nested loop_ pasa a ser mejor que _merge join_
  cuando alguna tabla no está ordenada, y no es tan significativa la
  diferencia según cuál tabla se elija como externa.

### 10.4. Costos en tres o más tablas

Para $Q(A, B) \bowtie R(B, C) \bowtie S(C, D)$ hay, por ejemplo, dos
estrategias:

1. Calcular primero $W = Q(A, B) \bowtie R(B, C)$ y después
   $W(A, B, C) \bowtie S(C, D)$, sumando los costos de cada join de dos
   tablas.
2. Para cada tupla con valores $bc$ en $r$, seleccionar en $q$ con índice
   sobre $B$ y en $s$ con índice sobre $C$, y generar todas las tuplas $abcd$
   resultantes (como en el join con índice).

Con más de tres tablas, el orden de los joins se puede organizar como un árbol
"en profundidad a la izquierda" (cada join toma el resultado anterior y una
tabla base) o como un árbol "frondoso" (se combinan resultados intermedios
entre sí):

```mermaid
flowchart LR
    subgraph izq["((A ⋈ B) ⋈ C) ⋈ D"]
        direction TB
        J3a["⋈"] --> J2a["⋈"]
        J3a --> Da[(D)]
        J2a --> J1a["⋈"]
        J2a --> Ca[(C)]
        J1a --> Aa[(A)]
        J1a --> Ba[(B)]
    end
    subgraph fro["(A ⋈ B) ⋈ (C ⋈ D)"]
        direction TB
        J3b["⋈"] --> J1b["⋈"]
        J3b --> J2b["⋈"]
        J1b --> Ab[(A)]
        J1b --> Bb[(B)]
        J2b --> Cb[(C)]
        J2b --> Db[(D)]
    end
```

---

## 11. Reescritura de consultas

Muchas veces una consulta se puede reescribir de forma equivalente para que se
ejecute más rápido. En cada par, la versión **b** suele ser preferible a la
**a**:

- Comparación contra todos los valores vs. contra el máximo:

  ```sql
  -- a) para cada fila de a, N comparaciones (N = filas de b)
  SELECT * FROM a WHERE a.c1 > ALL (SELECT b.c1 FROM b);

  -- b) para cada fila de a, una sola comparación
  SELECT * FROM a WHERE a.c1 > (SELECT MAX(b.c1) FROM b);
  ```

- Subconsulta correlacionada vs. join:

  ```sql
  -- a)
  SELECT p.c1
  FROM productos AS p
  WHERE EXISTS (
      SELECT o.c2
      FROM ordenes AS o
      WHERE o.producto_id = p.producto_id AND o.producto_id = 2001
  );

  -- b)
  SELECT p.c1
  FROM productos AS p
  JOIN ordenes AS o
      ON p.producto_id = o.producto_id
  WHERE o.producto_id = 2001;
  ```

- Distribuir condiciones: `WHERE p OR (q AND r)` vs.
  `WHERE (p OR q) AND (p OR r)`.

- Reemplazar una correlación por la constante que ya se conoce:

  ```sql
  -- a)
  SELECT * FROM tab1
  WHERE tab1.c1 = 10
    AND tab1.c2 = (SELECT MAX(tab2.c2) FROM tab2 WHERE tab2.c1 = tab1.c1);

  -- b)
  SELECT * FROM tab1
  WHERE tab1.c1 = 10
    AND tab1.c2 = (SELECT MAX(tab2.c2) FROM tab2 WHERE tab2.c1 = 10);
  ```

- `OR` vs. `UNION ALL`, si las dos columnas tienen índice:

  ```sql
  -- a)
  SELECT * FROM empleados
  WHERE puesto_id = 'ST_CLERK' OR departamento_id = 50;

  -- b)
  SELECT * FROM empleados WHERE puesto_id = 'ST_CLERK'
  UNION ALL
  SELECT * FROM empleados
  WHERE departamento_id = 50 AND puesto_id <> 'ST_CLERK';
  ```

- Evitar funciones sobre la columna (ver la sección 13):

  ```sql
  -- a)
  SELECT columna FROM tabla WHERE LOWER(columna) = 'name';

  -- b)
  SELECT columna FROM tabla WHERE columna = 'NAME' OR columna = 'name';
  ```

- `UNION` de dos consultas sobre la misma tabla vs. una sola consulta:

  ```sql
  -- a)
  SELECT columna_1, columna_2 FROM tabla_1 WHERE columna_1 = valor
  UNION
  SELECT columna_1, columna_2 FROM tabla_1 WHERE columna_2 = valor;

  -- b)
  SELECT DISTINCT columna_1, columna_2
  FROM tabla_1
  WHERE columna_1 = valor OR columna_2 = valor;
  ```

---

## 12. Consideraciones para crear índices

1. La **frecuencia** con que se recuperan datos de una tabla a partir del valor
   de una columna específica.
2. En qué medida la columna se usa para construir **joins** con otras tablas.
3. Si los datos de la columna se necesitan **en el mismo orden** la mayoría de
   las veces: un índice cluster sobre una columna acelera mucho las consultas
   con `ORDER BY` por esa columna.
4. Cuando hay que **evitar valores duplicados** en una columna (`PRIMARY KEY` o
   índice `UNIQUE`). Esto es una decisión de **diseño**, no de _performance_.
5. **No indexar** columnas con relativamente pocos valores distintos (baja
   selectividad).
6. Columnas que agrupan las filas de la tabla en distintas categorías
   (`GROUP BY ...`).
7. Analizar el uso de **índices cluster** para:
   - Columnas con una cantidad importante de valores distintos que se usan en
     consultas con `BETWEEN`, `>`, `>=`, `<` y `<=`.
   - Columnas que se acceden secuencialmente.
   - Columnas que se usan frecuentemente en consultas con join o `GROUP BY`
     (típicamente, las claves foráneas).
   - Un índice sobre las columnas del `ORDER BY` o del `GROUP BY` elimina la
     necesidad de ordenar la tabla.
   - **No** usarlos en columnas que cambian muy frecuentemente: cada vez que se
     cambia esa columna se reubica toda la fila.

### 12.1. _Covering index_

Un índice no cluster que incluye (o "cubre") **todas** las columnas que usa
una consulta se llama **_covering index_**. Como los valores están en las hojas
del índice, la consulta se puede resolver sin acceder a las páginas de datos de
la tabla. Por ejemplo:

- Un índice por `(nombre)` cubre
  `SELECT p.nombre, COUNT(*) FROM personas AS p GROUP BY p.nombre;`.
- Un índice por `(nombre, telefono)` cubre
  `SELECT p.nombre, MIN(p.telefono) FROM personas AS p GROUP BY p.nombre;`, y
  también la consulta anterior.

```{warning} Cuidado
Se pueden crear muchos índices para acelerar las consultas, pero cada índice
hay que mantenerlo en cada actualización, así que pueden llegar a perjudicar
los `INSERT`, `UPDATE` y `DELETE`.
```

(indices-compuestos)=

### 12.2. Índices compuestos

Con un índice compuesto por `(a, b, c, d)`, solo se aprovecha el **prefijo**
de columnas de la clave que aparece en las condiciones:

| Condiciones del `WHERE`                   | Columnas de la clave usadas           |
| ----------------------------------------- | ------------------------------------- |
| `a = @a AND b = @b AND c = @c AND d = @d` | `a, b, c, d`                          |
| `a = @a AND b = @b AND c = @c`            | `a, b, c`                             |
| `a = @a AND b = @b AND d = @d`            | `a, b`                                |
| `a = @a AND c = @c AND d = @d`            | `a`                                   |
| `b = @b AND c = @c AND d = @d`            | No se puede usar el índice            |
| `b = @b AND a = @a`                       | Es posible que no lo use (SQL Server) |

---

## 13. SQL y performance

- **SQL no sabe que la igualdad es transitiva.** En una consulta como:

  ```sql
  SELECT c.cliente_id
  FROM pedidos_clientes AS c, productos AS p, envios AS s
  WHERE c.producto_id = p.producto_id
    AND c.producto_id = s.producto_id
    AND p.producto_id = s.producto_id;
  ```

  parece que la última condición sobra, pero es útil si están creados los
  índices correspondientes.

- **No se usa el índice en un `LIKE` si no se fija el comienzo:**
  `nombre LIKE '%a'` no lo usa; `nombre LIKE 'A%'` sí.

- **No se usan índices si la columna aparece dentro de funciones o
  cálculos en el `WHERE`:**

  | No usa índice                             | Sí usa índice                                          |
  | ----------------------------------------- | ------------------------------------------------------ |
  | `WHERE cant + 10 < 40`                    | `WHERE cant < 30`                                      |
  | `WHERE ISNULL(fecha, '2003-01-01') > HOY` | `WHERE fecha IS NOT NULL AND fecha > HOY`              |
  | `WHERE YEAR(fecha) = 2015`                | `WHERE fecha >= '2015-01-01' AND fecha < '2016-01-01'` |

- Usar `UNION ALL` en lugar de `UNION` cuando se pueda, aunque vengan tuplas
  duplicadas (se evita el ordenamiento para eliminarlas).

- Usar `UNION` en lugar de `OR`, si cada `SELECT` de la unión tiene buena
  _performance_.

- **Los _hints_ de índice no son una buena idea**, aunque la mayoría de los
  SGBD los tienen:
  - Afectan la _performance_ de forma negativa en casi todos los casos.
  - Si el índice se borra, el código da error.
  - En una base de datos las cosas cambian todo el tiempo, así que la elección
    que sirve hoy puede ser mala mañana.

  Ejemplo de _hint_ en SQL Server:

  ```sql
  SELECT c1, estado
  FROM t1 WITH (INDEX (ix1))
  WHERE estado = 1;
  ```

---

## 14. _Performance tuning_

Los factores que más afectan el rendimiento son:

- El **diseño** de la base (no es lo mismo una base operativa que un _data
  warehouse_).
- El **hardware** (memoria, E/S, ...).
- El _throughput_ de la **red**.
- La **fragmentación** (desfragmentar).
- Tener **índices apropiados** (selectivos, útiles).
- Tener las **estadísticas actualizadas** (las usa el optimizador).

### 14.1. Diseño para la optimización

- Diseñar en 3FN (redundancia mínima).
- **Particiones horizontales:** por ejemplo, si habitualmente se consultan las
  operaciones del mes y solo esporádicamente las del año, crear una tabla por
  mes y una vista del año.
- Columnas lo más pequeñas posible, y la menor cantidad posible en cada tabla.
- Elegir los tipos numéricos, de fecha y de cadena lo más pequeños y sencillos
  posible.
- Usar _constraints_ en lugar de _triggers_ cuando sea posible (en general es
  más eficiente).

### 14.2. Estadísticas

Las estadísticas que usa el optimizador son parecidas en todos los SGBD. Por
ejemplo (entre paréntesis, la tabla del catálogo donde se guardan en
Informix):

- Cantidad de filas de cada tabla (`systables.nrows`).
- Cuántas páginas usan los datos y cuántas los índices (`systables.npused`).
- Si las columnas son índice único o no (`sysconstraints`).
- Qué índices existen, y si son ascendentes o descendentes (`sysindexes`).
- Si el índice es cluster o no (`sysindexes.clust`).
- Cantidad de niveles del índice (profundidad del árbol).
- Valores mínimo y máximo de cada columna (`syscolumns.colmin` y `colmax`) y,
  en versiones más nuevas, datos sobre la distribución (`sysdistrib`).

### 14.3. Ver la estrategia del optimizador

Los SGBD permiten ver el plan elegido por el optimizador. Algunos ejemplos de
salida de `EXPLAIN` en Informix:

Sin índice sobre `empname`, se requiere una tabla temporal para ordenar:

```txt
QUERY:
select * from employee order by empname

Estimated Cost: 3
Estimated # of Rows Returned: 12
Temporary Files Required For: Order By

1) informix.employee: SEQUENTIAL SCAN
```

El máximo se resuelve leyendo solo el índice (_key-only_):

```txt
QUERY:
select max(deptnum) from department

Estimated Cost: 1
Estimated # of Rows Returned: 1

1) informix.department: INDEX PATH
    (1) Index Keys: deptnum (Key-Only) (Aggregate)
```

_Nested-loop join_ con _index scan_ en las dos tablas:

```txt
QUERY:
select empname, deptname from employee e, department d
where e.empdept = d.deptnum and e.empnum >= 100 and d.deptnum <= 80

Estimated Cost: 4
Estimated # of Rows Returned: 1

1) informix.e: INDEX PATH
    Filters: informix.e.empdept <= 80
    (1) Index Keys: empnum
        Lower Index Filter: informix.e.empnum >= 100
2) informix.d: INDEX PATH
    (1) Index Keys: deptnum
```

---

## 15. Programación y _performance_

**Transacciones lo más chicas posible.** Todo lo que no sea actualizar
(verificar datos, hacer cálculos, obtener valores por defecto) conviene hacerlo
**fuera** de la transacción, para mantener los bloqueos el menor tiempo
posible:

::::{tab-set}

:::{tab-item} Peor

```txt
procedimiento proc_1
    begin transaction
        -- 1: verificar los datos
        -- 2: hacer cálculos
        -- 3: obtener valores por defecto (fecha, usuario, ...)
        -- insertar / actualizar registros
    commit
```

:::

:::{tab-item} Mejor

```txt
procedimiento proc_1
    -- 1: verificar los datos
    -- 2: hacer cálculos
    -- 3: obtener valores por defecto (fecha, usuario, ...)
    begin transaction
        -- insertar / actualizar registros
    commit
```

:::

::::

Lo mismo con los ciclos: en lugar de abrir la transacción, recorrer, calcular
e insertar fila por fila, conviene calcular en una tabla temporal (o variable
de tabla) con la estructura de la tabla permanente, y recién al final abrir
la transacción e insertar/actualizar todo en una sola sentencia:

::::{tab-set}

:::{tab-item} Peor

```txt
procedimiento proc_1
    begin transaction
    loop
        calcular según algún criterio
        insertar / actualizar fila
    end loop
    commit / rollback
```

:::

:::{tab-item} Mejor

```txt
procedimiento proc_1
    crear tabla temporal con la estructura de la tabla permanente
    loop
        calcular según algún criterio
        insertar la fila en la tabla temporal
    end loop
    begin transaction
        insertar / actualizar en la tabla permanente, en una sola sentencia
    commit / rollback
```

:::

::::

**Eliminar cursores.** Por ejemplo, en SQL Server, en lugar de:

```sql
DECLARE cur1 CURSOR FOR
    SELECT name FROM master..sysdatabases;
OPEN cur1;
FETCH NEXT FROM cur1;
WHILE @@FETCH_STATUS = 0
BEGIN
    FETCH NEXT FROM cur1;
END;
CLOSE cur1;
DEALLOCATE cur1;
```

usar una variable de tabla con un identificador autoincremental:

```sql
DECLARE @cur1 TABLE (name VARCHAR(50), tid INT IDENTITY(1, 1));
DECLARE @maxid INT, @minid INT;

INSERT INTO @cur1 (name)
SELECT name FROM master..sysdatabases;

SELECT @maxid = MAX(tid), @minid = MIN(tid) FROM @cur1;

WHILE (@minid <= @maxid)
BEGIN
    SELECT name FROM @cur1 WHERE tid = @minid;
    SET @minid = @minid + 1;
END;
```

**Otras recomendaciones:**

- `IF EXISTS (SELECT * FROM tabla WHERE columna = 'xxx')` es preferible a
  `IF (SELECT COUNT(*) FROM tabla WHERE columna = 'xxx') > 0`.
- Usar vistas y _stored procedures_ para reducir el tráfico entre el cliente y
  el servidor, además de por seguridad y por el plan de optimización (sin
  olvidar actualizar las estadísticas).
- Dividir un SQL muy complejo en varios, dejando los resultados en una o
  varias tablas temporales (reduce los bloqueos, aunque no acelere el
  procedimiento).
- En la medida de lo posible, en esos SQL más chicos:
  - Usar condiciones de `WHERE` sobre índices sin duplicados.
  - Poner pocas columnas en el `SELECT`.
  - No usar `HAVING` ni `DISTINCT`.
  - No forzar al compilador con órdenes explícitas ni con subconsultas (`IN`).
  - No usar `ORDER BY`, `IN` ni `EXISTS`, salvo que realmente se justifique.

---

## 16. Preguntas de repaso

1. ¿Qué es la optimización de consultas?
2. ¿Qué relación hay entre índices y optimización? ¿Qué diferencia hay entre un
   índice cluster y uno no cluster?
3. Explicar dos o más características de la implementación o del diseño de una
   base de datos que pueden afectar la _performance_.
4. Sean $R_1(A, B, C)$ y $R_2(C, D, E)$ con claves $A$ y $C$ respectivamente.
   Si $r_1$ tiene 2000 tuplas y $r_2$ 500, con factor de bloqueo 100 en $R_1$
   y 5 en $R_2$, ¿cuál es la mejor estrategia para resolver
   `SELECT b, e FROM r1, r2 WHERE r1.a = r2.c`? Justificar.
5. Ante un `SELECT` sobre una sola tabla con dos condiciones unidas por `AND`,
   una sobre el campo $A$ y otra sobre el $B$ (ambas por `= valor`), ¿cuál será
   la estrategia más probable del SGBD para acceder a esa tabla?
   - a) Si existe un índice sobre $A$ y no sobre $B$, barre la tabla.
   - b) Si existe un índice compuesto $(A, B)$, lo usa.
   - c) Si existe un índice sobre $A$ y otro sobre $B$, usa ambos.
   - d) Ninguna de las anteriores.

**Bibliografía de la unidad:** Elmasri / Navathe, caps. 19 y 20; Korth,
Silberschatz y Sudarshan, caps. 13 y 14; C. J. Date, _An Introduction to
Database Systems_; R. Ramakrishnan, _Database Management Systems_.
