# Información No Estructurada y Nuevas Tendencias

```{note} Fuente
Este apunte es una introducción a los temas de la Unidad 4, armada a partir de
R. Elmasri y S. Navathe, _Fundamentals of Database Systems_ (6.ª ed.), caps. 12
(XML y datos semiestructurados), 26 (modelos de datos para aplicaciones
avanzadas), 27 (recuperación de información y búsqueda web), 28 (minería de
datos) y 25.9 (tendencias en bases distribuidas).
```

## 1. Datos estructurados, semiestructurados y no estructurados

- **Datos estructurados:** se representan con un formato estricto, definido de
  antemano en un esquema. Por ejemplo, cada fila de una tabla relacional tiene
  el mismo formato que las demás filas de esa tabla, y el SGBD controla que
  todos los datos respeten la estructura y las restricciones del esquema.
- **Datos semiestructurados:** tienen cierta estructura, pero no todos los
  datos tienen la misma: algunos atributos son comunes a varias entidades,
  otros existen solo en algunas, y se pueden agregar atributos nuevos en
  cualquier momento, sin un esquema predefinido. La información del esquema
  (nombres de atributos, relaciones, tipos) **está mezclada con los datos**,
  por eso también se los llama **autodescriptivos**. Se suelen representar
  como árboles o grafos; el ejemplo más común es **XML**.
- **Datos no estructurados:** información que no tiene un modelo formal bien
  definido, ni un lenguaje formal para representarla y razonar sobre ella, sino
  que se basa en la comprensión del lenguaje natural: textos, documentos,
  páginas web, correos electrónicos, imágenes, audio, video, etc.

**Ejemplo.** Una relación `casas(lote, direccion, superficie, precio)` es un
ejemplo de datos estructurados. Los contratos de compraventa de esas casas,
en cambio, son datos no estructurados: tienen cláusulas fijas y partes
variables, pueden incluir fotos de la inspección, y su formato cambia de un
lugar a otro.

### 1.1. XML

**XML** (_Extensible Markup Language_) es el estándar más usado para
representar e intercambiar datos semiestructurados. Un documento XML es un
árbol de **elementos** delimitados por etiquetas, que pueden tener
**atributos** y otros elementos anidados:

```xml
<proyectos>
    <proyecto>
        <nombre>ProductoX</nombre>
        <ubicacion>Bellaire</ubicacion>
        <trabajador>
            <empleado_id>123456789</empleado_id>
            <horas>32.5</horas>
        </trabajador>
    </proyecto>
</proyectos>
```

La estructura de un documento se puede describir con un esquema (DTD o XML
Schema), y existen lenguajes de consulta específicos (XPath, XQuery). Los SGBD
relacionales actuales permiten almacenar XML, y también publicar datos
relacionales como documentos XML.

---

## 2. Almacenamiento de información binaria

Para guardar información no estructurada (imágenes, audio, video, texto libre)
dentro de la base, SQL ofrece tipos de datos para **objetos grandes**:

- **BLOB** (_Binary Large Object_): cadenas de bits de gran tamaño, por
  ejemplo `BLOB(30G)`.
- **CLOB** (_Character Large Object_): cadenas de caracteres de gran tamaño.

Como estos valores pueden ser enormes, en general no se guardan dentro del
registro: el BLOB se almacena aparte, en un conjunto de bloques de disco, y el
registro contiene un **puntero** a él.

```{warning} Importante
El SGBD trata un BLOB como una secuencia de bits sin interpretar: puede
guardarlo y devolverlo, pero no "entiende" su contenido. Para buscar por
contenido hacen falta las técnicas de las secciones siguientes.
```

### 2.1. Bases de datos multimedia

Las **bases de datos multimedia** permiten guardar y consultar imágenes, video,
audio y documentos. La consulta típica es la **recuperación basada en el
contenido**: encontrar las fuentes que contienen determinados objetos o
actividades (por ejemplo, todos los videos en los que aparece una persona, o
en los que un jugador convierte un gol). Para eso hay que indexar las fuentes
según su contenido, lo que se puede hacer:

- **De forma automática**, analizando características matemáticas del
  contenido (con técnicas distintas para cada tipo de fuente).
- **De forma manual**, con una etapa de preprocesamiento en la que una persona
  identifica y cataloga los objetos y actividades de cada fuente.

Según el tipo de fuente:

- **Imágenes:** se guardan como una grilla de píxeles, en general comprimida
  (GIF, JPEG). Para buscar imágenes "parecidas" a una dada se usan funciones
  de distancia o transformaciones (rotación, traslación, escalado).
- **Video:** se representa como una secuencia de cuadros (_frames_), y se
  divide en segmentos con los mismos objetos o actividades, que son los que se
  indexan. También se comprime (MPEG).
- **Audio:** se usan transformadas discretas para identificar sus
  características principales (por ejemplo, la voz de una persona) e indexar
  por similitud.
- **Texto:** se indexa por las palabras clave que aparecen y su frecuencia,
  descartando las palabras comunes (_stopwords_).

---

## 3. Recuperación de información

La **recuperación de información** (_Information Retrieval_, IR) es el proceso
de recuperar documentos de una colección en respuesta a la consulta de un
usuario. Según Gerald Salton, uno de sus pioneros, es "la disciplina que se
ocupa de la estructura, el análisis, la organización, el almacenamiento, la
búsqueda y la recuperación de información", en el contexto de documentos no
estructurados.

| Bases de datos                                        | Recuperación de información                                  |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| Datos estructurados, con un esquema definido          | Datos no estructurados (texto libre, documentos)             |
| Consultas en un lenguaje formal (SQL)                 | Consultas libres, por palabras clave                         |
| El usuario conoce la estructura de la base            | El usuario no necesita conocer la estructura ni el contenido |
| Resultado exacto: las tuplas que cumplen la condición | Resultado aproximado, ordenado por relevancia                |

La herramienta básica de un sistema de IR es el **índice invertido**: para cada
término, la lista de los documentos en los que aparece. Los motores de
búsqueda web son hoy la forma dominante de encontrar información.

---

## 4. Nuevas tendencias

### 4.1. Modelos de datos para aplicaciones avanzadas

- **Bases de datos activas:** reaccionan automáticamente a eventos, con reglas
  evento-condición-acción. Los _triggers_ de SQL son la forma más difundida
  (ver [](./04-sql-creacion-actualizacion-integridad-de-la-base-de-datos.md)
  y la clasificación de restricciones en [](#restricciones-clasificacion)).
- **Bases de datos temporales:** guardan la evolución de los datos en el
  tiempo (tiempo de validez y tiempo de transacción), y no solo su estado
  actual.
- **Bases de datos espaciales:** guardan y consultan objetos en un espacio
  multidimensional (mapas, sistemas de información geográfica).
- **Bases de datos multimedia** (ver la sección 2.1).
- **Bases de datos deductivas:** usan reglas lógicas para deducir información
  nueva a partir de los hechos almacenados.

### 4.2. Minería de datos

La **minería de datos** (_data mining_) es el descubrimiento de conocimiento
nuevo e inesperado (patrones, reglas) a partir de grandes volúmenes de datos,
típicamente de un _data warehouse_ (ver
[](./11-data-warehouse-bdoo-y-bd-distribuidas.md)). Algunas técnicas son las
**reglas de asociación** (por ejemplo, "quienes compran pan suelen comprar
leche"), la **clasificación** y el **_clustering_** (agrupamiento).

### 4.3. Computación en la nube y bases _peer-to-peer_

Las tendencias actuales en el manejo de datos distribuidos se centran en
Internet, donde hay que manejar **petabytes** de datos de forma escalable,
dinámica y confiable:

- **Computación en la nube (_cloud computing_):** ofrecer infraestructura,
  plataformas y software como servicios a través de Internet. Las bases
  tradicionales resultaron insuficientes para este volumen, lo que llevó a
  nuevas arquitecturas: los datos se **particionan** (por ejemplo, por un
  valor _hash_) y cada partición se maneja de forma independiente, evitando
  la coordinación global del _commit_. A cambio, el soporte de transacciones es
  menos estricto que en las bases tradicionales, y cada aplicación elige qué
  grado de consistencia necesita (un buscador puede tolerar una consistencia
  más débil; un editor de texto colaborativo, no).
- **Bases de datos _peer-to-peer_:** los nodos se comunican directamente entre
  sí, sin un servidor central.

---

## 5. Preguntas de repaso

1. ¿Qué diferencia hay entre datos estructurados, semiestructurados y no
   estructurados? Dar un ejemplo de cada uno.
2. ¿Por qué se dice que los datos semiestructurados son autodescriptivos?
3. ¿Cómo se almacena información binaria (audio, video, imágenes) en una base
   de datos relacional? ¿Qué limitaciones tiene?
4. ¿Qué es la recuperación basada en el contenido?
5. ¿En qué se diferencia un sistema de recuperación de información de un
   SGBD?
6. ¿Qué es una base de datos activa? ¿Qué mecanismo de SQL la implementa?
