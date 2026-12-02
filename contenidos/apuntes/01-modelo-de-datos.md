# Modelo de datos

## 1. Introducción

Antes de hablar de modelos de datos conviene preguntarse por qué se usan modelos
en primer lugar. Un modelo es, ante todo, una forma de comunicación: para que
funcione, quienes lo usan deben compartir cierto conocimiento común sobre qué
representa cada símbolo y cada regla. Todo modelo remarca ciertos aspectos de la
realidad y descarta otros (nunca es la realidad misma), y se describe siempre en
algún lenguaje (gráfico, matemático, textual).

> "Highways are not painted red, rivers don't have county lines running down the
> middle, and you can't see contour lines on a mountain." (Kent, 1978)

Un **modelo de datos** es una herramienta para obtener, a partir de los datos,
una abstracción del mundo real que se quiere representar. No alcanza con guardar
los "valores", hace falta conservar también una interpretación o significado de
esos valores. Por eso un buen modelo de datos debe ser, a la vez:

- **Flexible**, para poder reflejar un mundo real que no es estático, y las
  distintas interpretaciones (vistas) que tienen de él los distintos
  observadores.
- **Expresivo** (con suficiente potencia semántica) como para describir esa
  realidad de la forma más exacta posible. Tiene que mostrar el "bosque", no
  los árboles.

Como cualquier modelo (matemático, físico, económico, un mapa, un plano), es
imposible representarlo todo: hay que tener claros los límites de lo que se
quiere representar y para qué se lo necesita (de ahí la idea de datos
**operativos**).

Formalmente:

> Un **modelo de datos** provee las reglas para representar la estructura de los
> datos, sus restricciones, y las operaciones permitidas sobre ellos.

### 1.1. Niveles o tipos de modelo de datos

Según el tipo de usuario que los interpreta, se distinguen tres niveles:

- **Modelo de alto nivel (conceptual):** Pensado para usuarios finales, describe
  la realidad con conceptos cercanos a cómo la gente percibe el mundo
  (entidades, relaciones), sin detalles de implementación.
- **Modelo de representación (implementación):** Sus conceptos pueden ser
  entendidos por los usuarios finales, aunque ya no están tan alejados de la
  forma en que los datos se organizan dentro de la computadora, ocultan algunos
  detalles de almacenamiento. Son los más usados por los sistemas gestores de
  bases de datos comerciales. Hay cuatro modelos históricamente relevantes en
  este nivel: el **relacional**, el de **red**, el **jerárquico** y el
  **orientado a objetos**.
- **Modelo de bajo nivel (físico):** Dirigido a especialistas en computación,
  describe cómo se almacenan realmente los datos (formatos de registro,
  ordenamiento, rutas de acceso, índices).

### 1.2. ¿Qué debe poder describir un modelo de datos?

Un modelo de datos es, en definitiva, una colección de herramientas conceptuales
para describir:

- Los datos.
- Las relaciones entre esos datos.
- Su semántica (el significado que tienen).
- Las restricciones de consistencia que deben cumplir.

**Ejemplos de modelos de datos** usados en la práctica: el modelo relacional, el
modelo entidad-relación, el modelo de datos orientado a objetos, y modelos de
datos semiestructurados (XML). Lo precedieron históricamente el modelo de datos
de red y el modelo de datos jerárquico.

(modelo-de-datos-definicion-formal)=

### 1.3. Definición formal y propiedades

Otra definición, más completa, de modelo de datos es:

> "Un conjunto de conceptos, reglas y convenciones bien definidos que nos
> permiten aplicar una serie de abstracciones a fin de describir y manipular
> los datos de un cierto mundo real que deseamos almacenar en la base de
> datos." (UCLM-ESI, F. Ruiz)

Un modelo de datos tiene que poder recoger tanto los aspectos **estáticos**
como los **dinámicos** de la realidad, por lo que se lo define formalmente como
el par:

$$
MD = \langle G, O \rangle
$$

- $G$ es el conjunto de **reglas de generación**, que permiten representar la
  componente estática: describir las estructuras del universo del discurso.
- $O$ es el conjunto de **operaciones** autorizadas sobre esas estructuras, que
  permiten representar la componente dinámica. Toda operación debe transformar
  un estado válido de la base en otro estado igualmente válido.

La componente estática, expresada con una sintaxis concreta, es el **Lenguaje
de Definición de Datos** (LDD o DDL); la componente dinámica es el **Lenguaje
de Manipulación de Datos** (LMD o DML). Ambos forman el **Lenguaje de Datos**.
Los SGBD suelen tener además un **Lenguaje de Consulta** (_Query Language_,
QL) y un **Lenguaje de Control** (_Control Language_).

**Propiedades estáticas:**

- **Elementos permitidos.** No son los mismos en todos los modelos (varían
  sobre todo en terminología), pero en general son:
  - **Objetos** (entidades, relaciones, registros, etc.).
  - **Asociaciones** entre objetos (interrelaciones, _sets_, etc.).
  - **Propiedades** o características de los objetos o asociaciones
    (atributos, campos, elementos de datos, etc.).
  - **Dominios:** conjuntos nominados de valores homogéneos sobre los que se
    definen las propiedades.
- **Elementos no permitidos y restricciones:** inherentes y de integridad (o
  semánticas), ver [](#restricciones-clasificacion).

La representación de los elementos permitidos depende de cada modelo: puede
hacerse en forma de grafos (E-R, UML) o de tablas (relacional).

**Propiedades dinámicas** (el conjunto de operadores):

- **Localización** (búsqueda).
- **Acción** (recuperar, borrar, insertar, modificar).

### 1.4. Modelos según el nivel de abstracción (arquitectura ANSI)

Según el nivel de abstracción que se considere dentro de la arquitectura ANSI,
se distinguen modelos:

- **Externos:** el punto de vista de cada usuario en particular.
- **Globales:** el punto de vista del conjunto de usuarios (la empresa).
- **Internos:** el punto de vista de la máquina.

Se habla de **modelos lógicos** para referirse tanto a los globales como a los
externos, porque ambos describen aspectos lógicos de los datos, frente a los
internos, que describen aspectos físicos.

A su vez, los modelos globales se dividen en:

- **Conceptuales o semánticos:** enfocados a describir el mundo real con
  independencia de la máquina. Por ejemplo, Entidad/Interrelación (E-R) y
  objetos (UML).
- **Convencionales o lógicos:** orientados a su implementación en un SGBD. Por
  ejemplo, jerárquico, red (Codasyl) y relacional.

### 1.5. Terminología según el paradigma

Un mismo concepto recibe nombres distintos según el paradigma desde el que se
lo mire:

| Paradigma           | Tipo    | Instancia            | Componente            |
| ------------------- | ------- | -------------------- | --------------------- |
| Histórico           | Carpeta | Formulario estándar  | Casillero rotulado    |
| _Mainframe_         | Archivo | Registro             | Campo                 |
| Modelado de datos   | Entidad | Instancia de entidad | Atributo              |
| Base de datos       | Tabla   | Fila                 | Columna               |
| Orientado a objetos | Clase   | Objeto               | Variable de instancia |

Fuente: Tom Johnston, _Data Management Paradigms and Terminology — A Tutorial
on Basic Normalization, Part 1_ (dataWarehouse.com, 2001).

---

## 2. Historia de las bases de datos

### 2.1. Hasta principios de los años 60

- Correspondencia total entre estructura lógica y física: cambiar el soporte de
  la información implicaba cambiar los programas.
- Procesamiento por lotes (_batch_).
- Los datos eran para una única aplicación: alto nivel de redundancia (cada
  usuario tenía sus propios archivos, por lo que el mismo dato terminaba
  repetido en varios archivos).
- Almacenamiento en **cintas** (acceso secuencial).
- Las transacciones sobre el archivo maestro se acumulaban en un archivo de
  transacciones que lo actualizaba cada cierto lapso de tiempo: retraso entre el
  momento en que se produce la transacción y el momento en que se procesa.
- No se contemplaba que distintas aplicaciones compartieran los mismos datos.

### 2.2. 1960–70

- Aparecen los métodos de acceso _random_, indexado o directo (acceso a un
  registro en particular sin recorrer todo el archivo).
- Almacenamiento en **discos** (bases de datos jerárquicas y de red).
- Procesamiento por lote, en línea o en tiempo real.
- Diferenciación (muy elemental todavía) entre organización física y lógica.

### 2.3. 1970–80

- Primeras bases de datos relacionales (Ingres, System R).
- Recuperación por múltiples claves.
- De una organización física se empiezan a derivar varias organizaciones
  lógicas.

### 2.4. 1980–90

- Independencia física y lógica de los datos.
- Arquitectura de 3 niveles (esquemas):
  - **Externo** (o subesquema, o vistas).
  - **Conceptual** (o lógico).
  - **Físico**.

### 2.5. Hitos históricos

| Año     | Hito                                                                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1961    | Bachman diseña para GE el primer SGBD: **IDS** (_Integrated Data Store_), modelo de red.                                                          |
| 1966    | **IMS** (_Information Management System_), desarrollado por IBM, modelo jerárquico.                                                               |
| 1970    | _"A Relational Model of Data for Large Shared Data Banks"_ — **Edgar Frank Codd**, IBM Research Laboratory, San Jose, California.                 |
| 1970    | Comienza el desarrollo de System R.                                                                                                               |
| 1974    | Comienza el desarrollo de INGRES (ambos, relacionales).                                                                                           |
| 1976    | _"The Entity-Relationship Model — Toward a Unified View of Data"_ — **Peter Pin-Shan Chen**, ACM Transactions on Database Systems, Vol. 1, No. 1. |
| 1979    | Primer SGBD comercial: **ORACLE**.                                                                                                                |
| 1985–87 | Norma preliminar de SQL. SGBD orientados a objetos. Arquitecturas cliente-servidor.                                                               |
| 1990s   | SGBDOO (orientados a objetos) comerciales.                                                                                                        |
| 1998    | Se acuña el término **NoSQL** (_Not Only SQL_).                                                                                                   |
| 2008    | Primera BD NoSQL comercial: **Cassandra**, código abierto mantenido por la Apache Software Foundation.                                            |

**Otras tendencias** que fueron apareciendo: bases de datos distribuidas,
espaciales, temporales, deductivas, multimedia, heterogéneas; _data mining_ y
_data warehousing_; interfaces web, XML, aplicaciones móviles; _big data_; y
sistemas especiales para CAD/CAM/CIM, experimentos científicos,
telecomunicaciones, SIG (sistemas de información geográfica), multimedia, CASE
y aplicaciones documentales.

### 2.6. Historia más reciente

**Bases de datos orientadas a objetos:** La aparición de lenguajes de
programación orientados a objetos en la década de 1980, junto con la necesidad
de almacenar y compartir objetos complejos y estructurados, llevó al desarrollo
de las bases de datos orientadas a objetos (OODB). En un principio se las vio
como competidoras de las relacionales, porque ofrecían estructuras de datos más
generales e incorporaban paradigmas útiles como tipos de datos abstractos,
encapsulamiento de operaciones, herencia e identidad de objeto. Sin embargo, la
complejidad del modelo y la falta de un estándar temprano limitaron su
adopción: hoy se usan sobre todo en aplicaciones especializadas (ingeniería de
diseño, multimedia, editorial, manufactura), con una penetración de mercado que
sigue siendo baja. Muchos de sus conceptos terminaron incorporados a los
sistema gestor de base de datos relacionales, dando lugar a los sistemas
**objeto-relacionales (ORDBMS)**.

**XML y el intercambio de datos en la web:** Con el auge del comercio
electrónico en los 90 se hizo evidente que gran parte de la información de las
páginas de e-commerce se extraía dinámicamente de un sistema gestor de base de
datos. XML se consolidó como el estándar principal para intercambiar datos
entre bases de datos y páginas web, combinando ideas del modelado de documentos
con ideas del modelado de bases de datos.

**Extensión de los sistemas gestores de base de datos a nuevas aplicaciones:**
El éxito de las bases de datos en aplicaciones tradicionales llevó a intentar
usarlas en dominios que antes empleaban estructuras de datos propias:
aplicaciones científicas (física de alta energía, genoma humano),
almacenamiento y recuperación de imágenes y video, _data mining_, aplicaciones
espaciales (SIG, navegación) y temporales (series económicas). Los sistemas
gestores de base de datos relacionales "puros" no eran del todo adecuados
para ellas por varias razones: hacían falta estructuras de datos más complejas
que una tabla plana, tipos de datos nuevos además de los numéricos y de
cadena, nuevas operaciones de consulta, y nuevas estructuras de almacenamiento
e indexación. Esto llevó a los proveedores a agregar funcionalidad general
(conceptos de orientación a objetos) o módulos opcionales específicos (por
ejemplo, un módulo de series de tiempo).

Muchas organizaciones grandes combinan además paquetes como **ERP**
(_Enterprise Resource Planning_, que consolida áreas funcionales como
producción, ventas, finanzas o recursos humanos) y **CRM** (_Customer
Relationship Management_, centrado en procesamiento de pedidos, marketing y
atención al cliente), ambos apoyados sobre una o varias bases de datos
"back-end".

---

## 3. Definición de Base de Datos

> **Datos** son hechos conocidos que pueden registrarse y que tienen un
> significado implícito. (Elmasri / Navathe)

Existen varias definiciones de **base de datos**, que en el fondo apuntan a lo
mismo:

- **(Engels, 1972, citada por Date):** Colección finita no redundante de ítems
  de datos relacionados entre sí. En notación de conjuntos:
  $BD = \{\ \text{nombre};\ \text{esquema};\ \text{colección finita no
  redundante}\ \}$.
- **(Ullman, Jeffrey D.):** Colección de datos **"operativos"** usados por las
  múltiples funciones de una "empresa" en particular. Algunas aclaraciones:
  - Los datos de **entrada** actualizan y/o afectan a los datos operativos, y
    los de **salida** se derivan de ellos.
  - **Empresa** = emprendimiento (_enterprise_).
  - **Operativos** = ayudan a la toma de decisiones y/o afectan a la
    producción (sistemas de información, robótica).
- **(Elmasri / Navathe, 1994):** Colección de datos relacionados, con estas
  propiedades más explícitas:
  - Son hechos conocidos que pueden registrarse y tienen un significado
    implícito.
  - Representan algún aspecto del mundo real (el _mini-world_, universo del
    discurso o dominio del problema).
  - Forman un conjunto lógicamente coherente, con algún significado inherente
    (una colección aleatoria de datos no es una base de datos).
  - Tienen un objetivo: se diseñan, crean y mantienen para algo concreto, con
    usuarios y/o sistemas interesados en ellos.
- **Definición de síntesis (la que retoma la cátedra):** **Colección no
  redundante de datos operativos relacionados**, almacenados en forma más o
  menos permanente, para ser usados en forma integrada y compartida por las
  múltiples aplicaciones de una empresa.

**Motivación de una base de datos frente a los archivos tradicionales:**
Integración para facilitar el acceso y la actualización de los datos, evitar la
redundancia y permitir el multiacceso.

---

(objetivos-bd)=

## 4. Objetivos de una base de datos

- **Disponibilidad de los datos:** Poner a disposición una colección integrada
  de datos para una gran variedad de usuarios:
  - **A un costo razonable:** Eficiente en consultas y actualizaciones;
    eliminar o controlar la redundancia de datos.
  - **En formato entendible:** Mediante un lenguaje de definición de datos
    (DDL) y un diccionario de datos.
  - **Con acceso fácil:** Lenguajes de consulta (4GL, SQL, formularios,
    ventanas, menús), SQL embebido, utilitarios (carga, descarga,
    reorganización, estadísticas, monitoreo), generación de reportes, etc.
- **Integridad de los datos:** Asegurar su corrección y validación:
  - _Checkpoints_, recuperación y restauración.
  - Control de concurrencia y actualizaciones multiusuario.
  - Estadísticas y auditoría (financiera, legal).
- **Privacidad y seguridad:** Mediante esquemas/sub-esquemas y contraseñas.

Las funciones y la arquitectura del software que persigue estos objetivos (el
**Sistema Gestor de Base de Datos**) se desarrollan en el apunte
[](./03-sistema-gestor-de-base-de-datos.md).

## 5. Niveles de abstracción e independencia de los datos

- **Independencia física:** La habilidad de modificar el esquema físico sin
  cambiar el esquema lógico.
- **Independencia lógica:** La habilidad de modificar las vistas (esquema
  externo) sin cambiar el esquema lógico o conceptual.

Estas dos independencias son justamente lo que formaliza la **arquitectura de
tres niveles** mencionada en la sección de historia: esquema externo (vistas),
conceptual (lógico) y físico.

## 6. Ventajas del manejo centralizado de la información

- Reduce la redundancia (o al menos la controla).
- La actualización centralizada mantiene la consistencia y la integridad.
- Compartir datos es compartir recursos y compatibilizar requerimientos entre
  aplicaciones.
- Facilita la estandarización y, por lo tanto, la migración.
- Permite manejar la seguridad de forma centralizada.

## 7. Problemas en el manejo de la información

Es crítico que estos problemas estén bien resueltos, porque toda la información está centralizada:

| Problema                                          | Solución tradicional            |
| ------------------------------------------------- | ------------------------------- |
| Seguridad                                         | Backup, logs                    |
| Integridad / consistencia                         | Validación                      |
| Concurrencia (_deadlocks_, actualización parcial) | _Flags_, asignación de recursos |
| Privacidad (acceso no autorizado)                 | Claves, criptografía            |

---

## 8. El modelo relacional

El **modelo relacional** es un modelo lógico basado en la teoría de conjuntos.
Sus operaciones formales son el **álgebra relacional** y el **cálculo
relacional**.

Ideas centrales:

- Una **relación** (tabla) tiene filas (**tuplas**) y columnas (**atributos**).
- Los datos y sus relaciones se representan mediante relaciones (n-arias, en
  el sentido matemático). Pueden definirse por comprensión o por extensión.
- Dentro de una relación, los nombres de atributo no se repiten, y las filas
  tampoco se repiten.
- Cada tabla representa (o debería representar) los atributos de una
  entidad/objeto/elemento del mundo real, y debe tener un elemento
  identificador (un atributo, o varios atributos en conjunto).
- Las relaciones **entre** tablas son lógicas y dinámicas, no físicas: no hay
  "punteros" fijos entre registros, sino que se calculan en cada consulta a
  partir de los valores.

**Esquema de una relación:**

$$
R(A_1, A_2, \ldots, A_n)
$$

donde $R$ es el nombre de la relación y $A_1, A_2, \ldots, A_n$ son sus
atributos, cada uno con un dominio $D_1, D_2, \ldots, D_n$. Un **dominio**
$D_i$ es un conjunto de valores atómicos (indivisibles) permitidos para ese
atributo.

**Relación como instancia:**

- Es un conjunto de $n$-tuplas $r = \{\ t_1, t_2, \ldots, t_m\ \}$.
- Cada $n$-tupla $t$ es una lista ordenada de $n$ valores: $t = \langle v_1, v_2, \ldots, v_n \rangle$.
- Cada valor $v_i$ (con $1 \leq i \leq n$) pertenece a $\text{dom}(A_i)$, o bien es un valor **NULL**.

---

## 9. Esquema y estado de una base de datos

En cualquier modelo de datos es importante distinguir entre la **descripción**
de la base de datos y la base de datos misma:

- El **esquema** es esa descripción, se especifica durante el diseño y no se
  espera que cambie con frecuencia. Hay restricciones que son muy difíciles de
  representar en un esquema (por ejemplo, "los estudiantes de la carrera de
  Licenciatura en Sistemas deben cursar la materia P731096 antes de terminar
  el segundo año"), y que en la práctica terminan resolviéndose por fuera del
  esquema (con _triggers_, procedimientos, o simplemente en el código de la
  aplicación).
- El **estado** (u ocurrencia) es el conjunto de datos reales de la base de
  datos en un momento dado. Como los datos cambian con las operaciones sobre
  los registros, una base de datos atraviesa distintos estados a lo largo del
  tiempo; en cada estado, cada elemento del esquema tiene su propio conjunto
  actual de ocurrencias. Es decir, a un mismo esquema le pueden corresponder
  muchísimos estados distintos.

**Diferencia entre estado y esquema:** Al definir una base de datos nueva,
solo se especifica su esquema al sistema gestor de bases de datos: en ese
momento el estado correspondiente es el "estado vacío", sin datos. Cuando se
cargan los datos por primera vez, la base de datos pasa al "estado inicial". A
partir de ahí, cada operación de actualización produce un estado distinto. El
sistema gestor de bases de datos es responsable de que **todos** los estados de
la base sean válidos, es decir, que satisfagan la estructura y las
restricciones especificadas en el esquema, para lo cual el sistema gestor de
bases de datos guarda el esquema en su catálogo, de modo que su propio software
pueda consultarlo cuando lo necesite.

(fases-del-diseno)=

### 9.1. Fases del diseño de una base de datos

1. **Recolección y análisis de requerimientos:** Los diseñadores entrevistan a
   los futuros usuarios para entender y documentar sus requerimientos de
   información, con el mayor detalle posible. En paralelo conviene relevar los
   requerimientos **funcionales** (las operaciones o transacciones que se
   aplicarán sobre la base: obtención y actualización de datos).
2. **Diseño conceptual:** Se construye el **esquema conceptual** mediante un
   modelo de datos de alto nivel (típicamente, el modelo entidad-relación). Es
   una descripción breve de los requerimientos de los usuarios, con
   descripciones detalladas de los tipos de datos, las relaciones y las
   restricciones, expresadas con conceptos de alto nivel. Permite a quienes
   diseñan concentrarse en las propiedades de los datos sin preocuparse
   todavía por el almacenamiento, y verificar que se satisfacen todos los
   requerimientos sin conflictos entre ellos.
3. **Especificación de transacciones de alto nivel:** A partir del esquema
   conceptual, se especifican con las operaciones básicas del modelo de datos
   las transacciones que corresponden a las operaciones definidas por los
   usuarios.
4. **Diseño lógico:** Se traduce el esquema conceptual al modelo de datos de
   implementación que use el sistema gestor de bases de datos elegido (por
   ejemplo, al modelo relacional).
5. **Diseño físico:** Se especifican las estructuras de almacenamiento y la
   organización de los archivos de la base de datos. En paralelo, se diseñan e
   implementan los programas de aplicación (transacciones) que corresponden a
   las especificaciones de alto nivel.

### 9.2. Restricciones: Formalización básica

Sea $S$ un esquema, $DBS_k$ un estado (instancia) de la base, y $C_i$ una
restricción explícita sobre $S$:

- $C_i$ está **bien formada** si obedece la sintaxis para especificar
  restricciones en el esquema.
- $DBS_k$ **satisface** $C_i$ si $C_i$ es verdadera para $DBS_k$.
- $C_i$ es **satisfacible** si existe algún $DBS_k$ que la satisface, e
  **inválida** si no existe ninguno.
- $C_i$ es **consecuencia lógica** de $C_j, C_k, \ldots, C_n$ si se satisface
  siempre que se satisfacen $C_j, C_k, \ldots, C_n$ (por lo tanto, es
  redundante).
- $C_i$ es **equivalente** a $C_k$ si cada una es consecuencia lógica de la
  otra.
- Un esquema es **inconsistente** si no existe ningún estado que lo satisfaga,
  y **satisfacible** si al menos uno lo hace. Un estado satisface el esquema
  cuando satisface todas sus restricciones.

Las restricciones pueden expresarse de forma **estática** (condiciones sobre
los estados permitidos de la base) o **dinámica** (condiciones sobre las
operaciones, para que la base se mantenga en un estado permitido).

Algunos mecanismos habituales para expresar restricciones:

- **Dominios y roles** sobre los atributos -incluso asociarles unidades
  (metros, litros, \$) o restringir sus valores-; casi siempre se pueden
  reflejar en el esquema.
- **Cardinalidad** (general y máx/mín), **dependencia de existencia** (clave
  externa) y **dependencia funcional** son restricciones sobre entidades y
  relaciones.
- La elección de una **clave** es en sí misma una forma de expresar
  restricciones (dependencias funcionales entre atributos y/o entidades).
- En cambio, restricciones sobre **agregados** (por ejemplo, "el total de
  sueldos no puede superar los \$100.000") o sobre comparaciones entre
  instancias particulares (por ejemplo, "el gerente gana más que cada uno de
  sus empleados") son poco probables de representar directamente en el
  esquema; en los sistemas gestores de bases de datos relacionales actuales
  suelen resolverse con **triggers**.

Existen lenguajes para expresar restricciones y poder validarlas y/o
simplificarlas.

(restricciones-clasificacion)=

#### Clasificación de las restricciones

Hay dos grandes tipos:

- **Restricciones inherentes (del modelo):** las impone la propia naturaleza
  del modelo de datos, que no admite ciertas estructuras (por ejemplo, en el
  modelo relacional no puede haber dos filas iguales). Son inviolables.
- **Restricciones de integridad o semánticas (de usuario):** permiten captar
  la semántica del universo del discurso y verificar la corrección de los
  datos almacenados.

Según los instrumentos que ofrezca el modelo para definirlas y gestionarlas,
las restricciones de integridad pueden ser:

- **Propias del modelo:** las define el diseñador, pero su gestión es
  responsabilidad del modelo de datos, que las reconoce y las guarda en el
  esquema. Al estar almacenadas en la base (y no en los programas), ninguna
  aplicación las puede violar.
- **Ajenas al modelo:** son por completo responsabilidad del diseñador, porque
  el modelo no las reconoce ni ofrece instrumentos para manejarlas.

**Componentes de una restricción de integridad.** Se las puede pensar como
reglas **ECA** (Evento, Condición, Acción):

- **Evento:** la operación de actualización (inserción, borrado o
  modificación) cuya ejecución obliga a comprobar la restricción.
- **Condición:** en general, una proposición lógica sobre uno o varios
  elementos del esquema, que puede ser verdadera o falsa.
- **Acción:** lo que se hace según el resultado de evaluar la condición
  (rechazar la operación, informar al usuario, corregir el error, etc.).

Además pueden tener un **nombre** que las identifique, y puede indicarse el
**momento** en que se evalúa la condición.

Las restricciones propias se dividen, según haya que definir o no la acción,
en:

- **De acción general:** hay que programar un procedimiento que determine la
  acción:
  - **Procedimientos almacenados:** tanto la condición como la acción se
    definen de forma procedimental.
  - **Restricciones de disparo (_triggers_):** la condición se formula de
    forma declarativa (una proposición lógica) y su cumplimiento "dispara" una
    acción especificada de forma procedimental.
- **De acción específica:** la acción (en general, el rechazo de la operación)
  está implícita en la propia restricción:
  - **De condición general:** la condición se define mediante una proposición
    lógica, y si no se cumple la operación se rechaza. En SQL-92 hay dos
    tipos:
    - **De verificación:** la condición está definida sobre uno o varios
      atributos de un mismo elemento (por ejemplo, un `CHECK` dentro de un
      `CREATE TABLE`).
    - **De aserción:** análogas a las anteriores, pero pueden referirse a más
      de un elemento del esquema, porque tienen existencia (y nombre) propios
      (`CREATE ASSERTION ...`).
  - **De condición específica** (también llamadas de "caso especial" o
    "implícitas"): son las opciones que ofrece cada modelo al definir los
    elementos de su esquema y que en realidad son restricciones. En el modelo
    relacional: `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, etc.

```mermaid
flowchart TD
    R[Restricciones] --> I[Inherentes del modelo]
    R --> S[De integridad o semánticas]
    S --> P[Propias del modelo]
    S --> A[Ajenas al modelo]
    P --> AG[De acción general]
    P --> AE[De acción específica]
    AG --> SP[Procedimientos almacenados]
    AG --> TR[De disparo: triggers]
    AE --> CG[De condición general]
    AE --> CE["De condición específica: PRIMARY KEY, FOREIGN KEY, NOT NULL"]
    CG --> V["De verificación: CHECK"]
    CG --> AS["De aserción: CREATE ASSERTION"]
```

La forma en que SQL implementa varias de estas restricciones se ve en
[](#sql-constraints).

(mecanismos-de-abstraccion)=

### 9.3. Mecanismos de abstracción

El proceso de abstracción ayuda a modelar los datos porque obliga a centrarse
en lo esencial, pasando por alto aspectos que no son relevantes para los
objetivos de la representación. En la bibliografía aparecen principalmente
cuatro mecanismos: **clasificación**, **agregación**, **generalización** y
**asociación** (algunos autores consideran a esta última un tipo especial de
agregación). Tres de ellos aparecen una y otra vez al diseñar modelos de datos:

1. **Clasificación / instanciación:** "Juan y Pedro son Empleados" clasifica
   objetos concretos bajo un tipo, abstrayendo las características comunes a
   un conjunto de ejemplares para crear una categoría a la que pertenecen;
   "Juan es una instancia del tipo Empleado" es la operación inversa
   (instanciación o particularización).
2. **Generalización / especialización:** "Estudiantes y Empleados son
   Personas" generaliza tipos particulares en uno más general (menos
   específico, dejando de lado detalles) mediante la relación **IS-A** ("es
   un"). La especialización es la operación inversa: "Estudiante es un caso
   especial de Persona".
3. **Inclusión / agregación:** "Motor, chasis, ... forman un Auto" es una
   relación **PART-OF** ("formado por"). Se la suele llamar _agregación_,
   aunque estrictamente lo opuesto de "inclusión" en castellano sería
   "desagregación". Dicho de otro modo, la agregación construye un nuevo
   elemento del modelo como compuesto de otros (sus componentes, relación
   ES_PARTE_DE). Como caso particular, un `Empleado` está "formado por" su
   nombre, su dirección, su legajo, etc.

Estos tres mecanismos reaparecen, formalizados, en el modelo entidad-relación:
la generalización/especialización da lugar a las jerarquías de
superclase/subclase, y la agregación a las relaciones "parte-de".

### 9.4. De los archivos tradicionales al modelo relacional

Un ejemplo clásico permite ver por qué se llegó al modelo relacional. Pensando
en un archivo tradicional para cursos, profesores y alumnos:

```txt
Curso: nro., título, descripción, cursos anteriores necesarios × n, {cuándo, dónde, forma} × m
Profesores: nro. legajo, nombre, {curso, cuándo, dónde, forma} × l, datos como empleado
Alumnos: nro. legajo, nombre, {curso, cuándo, dónde, forma} × p, datos como empleado
```

Este diseño tiene dos problemas serios:

- **Longitud variable**: No se sabe de antemano cuánto valen $n$, $m$, $l$ y
  $p$.
- **Redundancia** Los datos de cada curso se repiten en cada registro que lo
  referencia, salvo que exista alguna forma de acceso directo.

Una **estructura jerárquica** (asociar a un registro "padre" varios registros
"hijo" que dependen de él) resuelve parcialmente el problema, pero sigue
arrastrando redundancia (los datos de un curso se repiten en sus
prerrequisitos, o los de un profesor si dicta más de un curso) y problemas de
consistencia (un profesor solo "existe" en el modelo si está dictando algún
curso, aunque como empleado exista igual). Funciona bien cuando la estructura
jerárquica es real (un organigrama, una lista de partes con una cantidad
máxima de niveles conocida) o cuando hay pocos archivos relacionados (no más
de dos o tres). Un paso más flexible es la **estructura en red**, donde un
registro puede depender de varios y a la vez tener varios dependientes.

El **modelo relacional** resuelve ambos problemas apoyándose en registros
"sueltos" (tuplas) agrupados en archivos (tablas), donde las únicas relaciones
permitidas son intra-registro (entre datos de una misma tupla), y las
relaciones entre tablas se implementan por **comparación** de valores en lugar
de por punteros físicos:

```txt
cursos(numero, título)
prerrequisitos(numero_de_curso, numero_de_prerrequisito)
dictados(numero_de_curso, numero_de_dictado, fecha, lugar)
profesores(numero_de_curso, numero_de_dictado, numero_de_legajo)
estudiantes(numero_de_curso, numero_de_dictado, numero_de_legajo, calificacion)
empleados(numero_de_curso, nombre, ...)
```

Este esquema es aplicable a casi cualquier situación "estándar".

---

## 10. Modelos en el desarrollo de sistemas

Los modelos de datos no son los únicos: cada tipo de sistema se apoya en
herramientas de modelado distintas, según la característica que más interese
lograr.

| Tipo de sistema         | Herramientas o modelos                        | Característica buscada     |
| ----------------------- | --------------------------------------------- | -------------------------- |
| _On-line_               | Generador de interfaces, diseño de interfaces | Amigable                   |
| Tiempo real             | Modelo _state-transition_                     | Rápido y confiable         |
| Operacionales           | DFD (diagrama de flujo de datos)              | Adaptable (_customizable_) |
| Soporte de decisiones   | DER (diagrama entidad-relación)               | Facilidad de consultas     |
| Basados en conocimiento | Lenguajes de IA                               | Específicos de dominio     |

**Principios generales a tener en cuenta en el análisis:**

- Si el sistema es muy especializado, no se adapta a crecimientos ni cambios.
- Si es de propósito muy general, no es óptimo.
- Cuanto más grande, más recursos consume y más difícil es de mantener.
- Todo sistema es parte de uno más grande y puede dividirse en subsistemas.
- Los sistemas crecen.

**Para qué se usan las herramientas de modelado en el análisis:**

- Localizar las funciones principales y postergar las menos importantes.
- Comunicarse con el usuario, para que los cambios y correcciones sean menos
  riesgosos y costosos.
- Documentar para el cliente lo que se entendió.
- Documentar para los desarrolladores lo que hay que hacer.

```{tip} Consejo
Hay que estar dispuesto a tirar el modelo.
```

---

## 11. Preguntas de repaso

1. Definición de base de datos (no de SGBD).
2. Un modelo de datos debe poder expresar y/o representar los datos, las
   relaciones y las restricciones del mundo real. Ejemplificar dos
   restricciones posibles en un modelo de datos y explicar cómo se implementan
   en un SGBD relacional.
3. ¿Qué diferencia hay entre esquema e instancia (estado) de una base de
   datos?
4. Indicar cuál de las siguientes afirmaciones es verdadera en una base de
   datos relacional:
   - a) Es posible modificar el esquema de una base de datos de forma
     transparente para la mayoría de los usuarios y/o aplicaciones.
   - b) Es posible modificar la implementación física de una base de datos de
     forma transparente para todos los usuarios y/o aplicaciones (excepto,
     tal vez, cuestiones de _performance_).
   - c) Ambas.
   - d) Ninguna de las anteriores.
5. Se llama dominio de un atributo:
   - a) Al conjunto de valores posibles del atributo.
   - b) Al conjunto de valores que existen en la tabla para ese atributo.
   - c) Al conjunto de los índices sobre ese atributo.
   - d) Ninguna de las anteriores.
6. Definir los siguientes conceptos: dato, tipo de dato, campo, registro,
   tabla, relación.
