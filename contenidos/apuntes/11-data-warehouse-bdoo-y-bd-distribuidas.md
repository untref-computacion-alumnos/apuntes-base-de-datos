# Data Warehouse, Bases de Datos Orientadas a Objetos y Bases de Datos Distribuidas

```{note} Fuente
Este apunte es una introducción a los temas de la Unidad 4, armada a partir de
R. Elmasri y S. Navathe, _Fundamentals of Database Systems_ (6.ª ed.), caps.
29 (_data warehousing_ y OLAP), 11 (bases de datos de objetos y
objeto-relacionales) y 25 (bases de datos distribuidas). Para profundizar,
conviene ir directamente a esos capítulos.
```

## 1. _Data warehouse_

### 1.1. Definición

Las bases de datos tradicionales son **transaccionales**: soportan el
procesamiento de transacciones en línea (**OLTP**, _online transaction
processing_), con inserciones, actualizaciones y borrados, y están optimizadas
para consultas que tocan una parte pequeña de la base y para transacciones que
modifican pocas tuplas. Un **_data warehouse_** (almacén de datos), en cambio,
está pensado principalmente para aplicaciones de **soporte a la toma de
decisiones**: está optimizado para la recuperación de datos, no para el
procesamiento rutinario de transacciones.

W. H. Inmon, a quien se le atribuye el término, caracteriza al _data
warehouse_ como una colección de datos:

- **Orientada a temas** (_subject-oriented_).
- **Integrada:** reúne datos de múltiples fuentes, que pueden incluir bases de
  distintos modelos de datos y archivos de sistemas y plataformas
  independientes.
- **No volátil:** la información cambia mucho menos seguido que en una base
  transaccional, y se actualiza periódicamente (en general, de forma
  incremental) según una política de refresco.
- **Variable en el tiempo** (_time-variant_): guarda datos históricos, que
  permiten análisis de series temporales y de tendencias.

Sobre un _data warehouse_ se apoyan tres tipos de aplicaciones:

- **OLAP** (_online analytical processing_): análisis de datos complejos del
  _data warehouse_.
- **DSS** (_decision-support systems_), también llamados EIS (_executive
  information systems_): dan a quienes toman decisiones en la organización
  datos de más alto nivel para decisiones complejas e importantes.
- **Minería de datos** (_data mining_): descubrimiento de conocimiento nuevo e
  inesperado a partir de los datos.

| Característica      | Base transaccional (OLTP)         | _Data warehouse_ (OLAP)                     |
| ------------------- | --------------------------------- | ------------------------------------------- |
| Objetivo            | Operaciones del día a día         | Soporte a la toma de decisiones             |
| Operaciones típicas | Muchas transacciones cortas       | Consultas complejas sobre grandes volúmenes |
| Actualización       | Continua, por transacción         | Periódica, por lotes (no volátil)           |
| Datos               | Actuales                          | Históricos, integrados de varias fuentes    |
| Diseño              | Normalizado (ver formas normales) | Multidimensional                            |

### 1.2. Proceso de carga (ETL)

Los datos llegan al _data warehouse_ desde las bases operativas y otras
fuentes (incluso archivos), después de limpiarlos y reformatearlos. Este
proceso lo hacen herramientas llamadas **ETL** (_extraction, transformation
and loading_: extracción, transformación y carga).

```mermaid
flowchart LR
    BD[(Bases de datos)] --> L[Limpieza]
    OF[Otras fuentes] --> L
    L --> R[Reformateo]
    R --> DW[(Data warehouse + metadatos)]
    DW --> OLAP[OLAP]
    DW --> DSS[DSS / EIS]
    DW --> DM[Minería de datos]
```

Por su volumen (en general uno o dos órdenes de magnitud mayor que el de las
bases de origen), hay distintas variantes:

- **_Data warehouses_ corporativos:** proyectos enormes, que requieren mucha
  inversión de tiempo y recursos.
- **_Data warehouses_ virtuales:** vistas materializadas de las bases
  operativas, para acceder a ellas de forma eficiente.
- **_Data marts_:** orientados a un subconjunto de la organización (por
  ejemplo, un departamento), más acotados.

### 1.3. Modelo multidimensional

Los modelos multidimensionales organizan los datos en matrices
multidimensionales llamadas **cubos de datos** (o **hipercubos**, si tienen más
de tres dimensiones). Por ejemplo, las ventas se pueden organizar por
**producto**, **región** y **trimestre fiscal**: cada celda del cubo tiene las
ventas de un producto, en una región, en un trimestre.

Operaciones típicas:

- **Pivoteo (_pivoting_ o rotación):** rotar el cubo para ver otra orientación
  de los ejes (por ejemplo, regiones como filas y trimestres como columnas).
- **_Roll-up_:** subir en la jerarquía de una dimensión, agrupando en unidades
  más grandes (por ejemplo, de productos a categorías de productos, o de
  semanas a trimestres o años).
- **_Drill-down_:** lo contrario, bajar a una vista más detallada (por
  ejemplo, de ventas por país a ventas por región y por subregión).

El almacenamiento multidimensional usa dos tipos de tablas:

- **Tablas de hechos:** una tupla por cada hecho registrado, con las variables
  medidas u observadas y punteros (claves foráneas) a las tablas de
  dimensiones.
- **Tablas de dimensiones:** las tuplas con los atributos de cada dimensión.

Los dos esquemas más comunes son:

- **Esquema estrella:** una tabla de hechos y una única tabla por cada
  dimensión.
- **Esquema copo de nieve:** variante del esquema estrella en la que las
  tablas de dimensiones se organizan en jerarquías, normalizándolas.

```mermaid
erDiagram
    PRODUCTOS ||--o{ VENTAS : ""
    TRIMESTRES ||--o{ VENTAS : ""
    REGIONES ||--o{ VENTAS : ""
    VENTAS {
        int producto_id FK
        int trimestre_id FK
        int region_id FK
        decimal ingresos
    }
    PRODUCTOS {
        int producto_id PK
        string nombre
    }
    TRIMESTRES {
        int trimestre_id PK
        int trimestre
        int anio
    }
    REGIONES {
        int region_id PK
        string nombre
    }
```

```{note} Nota
A diferencia de las bases transaccionales, donde la normalización (ver
[](./08-descomposicion-y-formas-normales.md)) evita las anomalías de
actualización, en un _data warehouse_ los datos casi no se actualizan, así que
se acepta cierta redundancia (por ejemplo, en el esquema estrella) a cambio de
consultas más simples y rápidas.
```

---

## 2. Bases de datos orientadas a objetos

### 2.1. Motivación

Las bases de datos de objetos surgen para aplicaciones que necesitan
estructuras de datos más complejas que las tablas planas del modelo relacional
(por ejemplo, diseño asistido por computadora, multimedia o sistemas de
información geográfica), y para integrarse mejor con los lenguajes de
programación orientados a objetos.

### 2.2. Conceptos principales

- **Identidad de objeto:** cada objeto tiene un **identificador de objeto**
  (OID) único e inmutable, generado por el sistema, independiente de los
  valores de sus atributos. A diferencia de los objetos, los **literales** son
  valores sin OID.
- **Encapsulamiento:** cada objeto incluye, además de su estructura, las
  **operaciones** (métodos) que se le pueden aplicar.
- **Herencia:** las clases se organizan en jerarquías, y las subclases heredan
  la estructura y las operaciones de sus superclases (ver la generalización y
  la especialización en [](./02-modelo-entidad-relacion.md)).
- **Estructura compleja:** los objetos se construyen anidando
  **constructores de tipos** (tupla, conjunto, lista, ...), lo que permite
  representar objetos complejos directamente.
- **Persistencia:** los objetos de un programa pueden hacerse persistentes (es
  decir, sobrevivir a la ejecución del programa) y quedar almacenados en la
  base.

Frente al diseño relacional, el diseño de una base de objetos se diferencia en
tres aspectos: las relaciones se representan con **referencias** (OID) en lugar
de claves foráneas, las clases incluyen **operaciones**, y se usa **herencia**.

### 2.3. El estándar ODMG

El estándar **ODMG 3.0** define, para las bases de objetos:

- Un **modelo de objetos**, con tipos predefinidos (`Object`, `Collection`,
  `Iterator`, `Set`, `List`, ...).
- **ODL** (_Object Definition Language_): para definir el esquema (clases con
  atributos, relaciones y operaciones; extensiones y claves).
- **OQL** (_Object Query Language_): un lenguaje de consulta con una sintaxis
  parecida a la de SQL, que agrega expresiones de camino (_path
  expressions_), herencia, métodos, relaciones y colecciones.
- **_Bindings_** con lenguajes de programación como C++.

### 2.4. Bases de datos objeto-relacionales

Muchos de estos conceptos se incorporaron al modelo relacional y al estándar
SQL (a partir de SQL:1999), dando lugar a las **bases de datos
objeto-relacionales**: tipos definidos por el usuario, identificadores de
objeto, referencias, herencia de tipos y tablas, y métodos asociados a los
tipos. Los SGBD relacionales más usados incorporan estas extensiones.

---

## 3. Bases de datos distribuidas

### 3.1. Definición

Una **base de datos distribuida** es una colección de múltiples bases de datos
**lógicamente interrelacionadas**, distribuidas en una red de computadoras. Un
**SGBD distribuido** es el software que la administra, haciendo que la
distribución sea **transparente** para el usuario.

Para que una base se considere distribuida tiene que haber, como mínimo:

- **Nodos (sitios) conectados por una red**, que transmite datos y comandos
  entre ellos.
- **Interrelación lógica** entre las bases conectadas.
- **Ausencia de restricción de homogeneidad:** no hace falta que todos los
  nodos sean idénticos en datos, hardware y software.

### 3.2. Transparencia

En una base centralizada, la transparencia se reduce a la independencia
lógica y física de los datos (ver el apunte [](./01-modelo-de-datos.md)). En
una base distribuida aparecen otros tipos:

- **De organización de los datos** (de distribución o de red): el usuario no
  necesita conocer la ubicación de los datos. Incluye la transparencia de
  **ubicación** (el comando es independiente de dónde están los datos y de
  dónde se emite) y la de **nombres** (un objeto se puede acceder sin
  ambigüedad por su nombre).
- **De replicación:** el usuario no sabe que existen copias de los datos en
  varios sitios.
- **De fragmentación:** el usuario no sabe que una relación está dividida en
  fragmentos.
- **De diseño y de ejecución:** no hace falta saber cómo está diseñada la base
  distribuida ni dónde se ejecuta una transacción.

### 3.3. Fragmentación, replicación y asignación

- **Fragmentación horizontal:** divide una relación en subconjuntos de
  **tuplas** (por ejemplo, los empleados de cada sucursal en el sitio de esa
  sucursal). Equivale a una selección ($\sigma$).
- **Fragmentación vertical:** divide una relación en subconjuntos de
  **columnas**, cada uno con la clave primaria para poder reconstruirla.
  Equivale a una proyección ($\pi$).
- **Replicación:** guardar copias de los mismos datos en varios sitios, para
  mejorar la disponibilidad, el rendimiento y la confiabilidad.
- **Asignación:** decidir en qué sitio se guarda cada fragmento (o cada
  réplica).

Una consulta global se transforma en varias consultas sobre los fragmentos. En
la optimización de consultas distribuidas, el **costo de comunicación** entre
sitios es un factor muy importante, y aparecen técnicas específicas como el
**semijoin** (mandar a otro sitio solo la columna de join, en lugar de la
relación completa).

### 3.4. Autonomía

Es el grado en que cada nodo puede operar de forma independiente. Puede ser de
**diseño** (independencia en el modelo de datos y en las técnicas de manejo de
transacciones), de **comunicación** (cada nodo decide qué información
comparte) y de **ejecución**. Según el grado de homogeneidad y de autonomía,
los sistemas van desde los SGBD distribuidos **homogéneos** hasta las **bases
de datos federadas** (sistemas heterogéneos con mucha autonomía local).

### 3.5. Ventajas

1. Mayor facilidad y flexibilidad para desarrollar aplicaciones en sitios
   geográficamente distribuidos.
2. Mayor **confiabilidad** (probabilidad de que el sistema esté funcionando en
   un momento dado) y **disponibilidad** (probabilidad de que esté disponible
   de forma continua durante un intervalo): si falla un sitio, los demás
   siguen funcionando, y si los datos estaban replicados, el usuario ni se
   entera.
3. Mejor **rendimiento**: los datos están más cerca de donde se usan, cada
   sitio tiene una base más chica y menos transacciones, y se puede ejecutar
   en paralelo.

### 3.6. Transacciones distribuidas

El control de concurrencia y la recuperación (ver
[](./09-transacciones-y-concurrencia.md) y
[](./10-recuperacion-privacidad-y-seguridad.md)) se complican: hay que tratar
con múltiples copias de los datos, con la falla de sitios individuales y de
enlaces de comunicación, y con el _commit_ distribuido. Para que una
transacción que actualiza datos en varios sitios sea atómica se usan
**protocolos de _commit_**, como el **_commit_ en dos fases** (_two-phase
commit_): en la primera fase, un coordinador pregunta a todos los sitios
participantes si están listos para confirmar; en la segunda, si todos
respondieron que sí, les ordena confirmar, y si alguno respondió que no (o no
respondió), les ordena abortar.

---

## 4. Preguntas de repaso

1. ¿Qué es un _data warehouse_? ¿En qué se diferencia de una base de datos
   transaccional?
2. Definir: OLAP, DSS, _data mart_, esquema estrella y esquema copo de nieve.
3. ¿Qué es el modelo multidimensional? Explicar las operaciones de pivoteo,
   _roll-up_ y _drill-down_.
4. ¿Qué características debe tener un identificador de objeto (OID)?
5. ¿En qué se diferencia el diseño de una base de objetos del de una base
   relacional?
6. ¿Qué es una base de datos distribuida? ¿Qué tipos de transparencia puede
   ofrecer un SGBD distribuido?
7. ¿Qué diferencia hay entre la fragmentación horizontal y la vertical? ¿Para
   qué sirve la replicación?
