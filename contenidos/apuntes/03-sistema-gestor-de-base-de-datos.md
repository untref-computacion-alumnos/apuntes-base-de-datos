# Sistema Gestor de Base de Datos (SGBD)

## 1. Definición

Un **Sistema de Gestión de Base de Datos** (_DBMS_ / SGBD) es el conjunto de
módulos de hardware y software que permite crear, mantener y administrar una
base de datos. Incluye la vista lógica (esquema, sub-esquema), la vista física
(tipo de archivo, métodos de acceso, _clustering_), el lenguaje de
manipulación de datos (DML), el lenguaje de definición de datos (DDL),
utilitarios, seguridad, recuperación, integridad, etc.

**Funciones principales:**

- **Crear:** Definir.
- **Reestructurar**.
- **Consultar:** Localizar, obtener.
- **Actualizar:** Agregar (insertar), eliminar, modificar.

> Estas operaciones pueden hacerse de a un registro por vez, o de forma
> multi-registro.

Un SGBD es lo que permite cumplir, en la práctica, los objetivos de una base de
datos (disponibilidad, integridad, privacidad y seguridad) descriptos en
[](#objetivos-bd).

## 2. Requisitos de un SGBD

- **Redundancia mínima y controlada** (para evitar las inconsistencias que
  provoca la actualización de datos repetidos).
- **Independencia** de los datos respecto de los programas y/o de los
  dispositivos físicos.
- **Versatilidad** para permitir estructuras adecuadas a cada aplicación.
- **Capacidad de resolver consultas no previstas**, y de formas distintas para
  distintos usuarios.
- **Resolución de los problemas clásicos** del manejo de información:
  seguridad, privacidad, concurrencia, integridad de datos (restricciones de
  dominio, restricciones referenciales, índices únicos, _stored procedures_
  y/o _triggers_), respaldo y recuperación.

## 3. Módulos principales del SGBD

- **DBM** (_Data Base Management_, manejador de base de datos): Es el "sistema
  operativo de la BD". Resuelve la interacción con el manejador de archivos
  del sistema operativo, controla integridad y consistencia usando el
  diccionario, controla la concurrencia y los permisos de acceso, y se ocupa
  de _backup_, recuperación y _logs_ de auditoría.
- **DML** (_Data Manipulation Language_, lenguaje de manipulación de datos):
  Permite el acceso y la manipulación de los datos (`SELECT`, `INSERT`, …).
  Puede ser **procedural** (el usuario dice qué quiere y cómo obtenerlo) o
  **no procedural** (el usuario dice solo qué quiere). Lo no procedural es más
  fácil de usar, pero en general genera código menos eficiente (lo cual puede
  compensarse con técnicas de optimización, ver [](#optimizacion-de-consultas)).
  La parte del DML dedicada
  específicamente a consultas se suele llamar _query_, y permite usar los
  datos organizados y relacionados según un modelo "visible" para el usuario.
- **DDL** (_Data Definition Language_, lenguaje de definición de datos):
  Describe en detalle los datos, la privacidad y la seguridad. El resultado de
  compilar sentencias DDL es un conjunto de tablas que se guarda en un archivo
  especial llamado **diccionario de datos** o **catálogo**, que contiene
  **metadatos** ("datos sobre datos"): nombres de archivos y de elementos de
  información, detalles de almacenamiento, correspondencias entre esquemas, y
  restricciones. Se lo consulta antes de leer o modificar los datos, al
  optimizar, y en muchas otras tareas del SGBD. Existe además un módulo
  especial, el DSDL, que define la estructura de almacenamiento y los métodos
  de acceso (en general, transparente para el usuario final).
- **DCL** (_Data Control Language_, lenguaje de control de datos): `GRANT`,
  `REVOKE`.

## 4. Arquitectura de un SGBD

**Tipos de usuario:**

- **Administrador de la BD (DBA):** Planificación de la base de datos.
- **Usuarios esporádicos:** Consultas interactivas.
- **Usuarios paramétricos**.
- **Programadores de aplicación**.

**Camino de una transacción programada / compilada:**

1. El **programador de aplicaciones** escribe programas con instrucciones DML
   embebidas en un lenguaje anfitrión.
2. Un **precompilador de DML** procesa esas instrucciones y las envía al
   **compilador del DML**, que las convierte en código objeto de acceso a la
   base de datos.
3. El texto del resto del programa se envía al **compilador del lenguaje
   anfitrión**.
4. El código objeto de las instrucciones DML y del resto del programa se
   enlazan, formando una **transacción compilada (programada)**, cuyo código
   ejecutable incluye llamadas al procesador de la base de datos en tiempo de
   ejecución.

**Camino de una consulta interactiva / orden privilegiada:**

1. Se ingresan enunciados DDL, órdenes privilegiadas o consultas interactivas.
2. Pasan por el **compilador de consultas** (o **procesador de consultas**), o
   por el **compilador de DDL**, según corresponda. El compilador de consultas
   analiza la sintaxis y el contenido de cada consulta y genera llamadas al
   procesador en tiempo de ejecución para atenderla; el compilador de DDL
   procesa las definiciones de esquemas y guarda sus descripciones
   (metadatos) en el catálogo.

**Núcleo del sistema, en tiempo de ejecución:**

- El **procesador de la base de datos en tiempo de ejecución** se encarga de
  los accesos a la base durante la ejecución: recibe operaciones de obtención
  o de actualización y las ejecuta sobre la base de datos, apoyándose en:
  - El **catálogo del sistema / diccionario de datos** (los metadatos).
  - El **gestor de datos almacenados** (gestor de archivos), que administra
    las estructuras de control de recuperación, concurrencia y respaldo, y se
    apoya a su vez en servicios básicos del sistema operativo para transferir
    datos de bajo nivel entre el disco y la memoria principal, pero
    controlando además aspectos propios, como el manejo de las áreas de
    almacenamiento intermedio (_buffers_) en memoria.
  - La **base de datos almacenada** físicamente en disco.

El siguiente diagrama resume estos módulos y sus interacciones:

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 40, 'rankSpacing': 55}, 'themeVariables': {'fontSize': '16px'}}}%%
flowchart TB
    DBA(Administrador de la BD)
    PA(Programador de aplicaciones)
    UsEsp(Usuarios esporádicos)
    UsPar(Usuarios paramétricos)

    DDL[Enunciados en DDL]
    OP[Órdenes privilegiadas]
    ProgApp[Programas de aplicación]
    ConsInt[Consultas interactivas]

    DBA --> DDL
    DBA --> OP
    PA --> ProgApp
    UsEsp --> ConsInt

    subgraph CaminoConsultas["DDL y consultas interactivas"]
        direction LR
        CompDDL[Compilador de DDL]
        CompCons[Compilador de consultas]
    end

    subgraph CaminoPrograma["Transacciones programadas"]
        direction TB
        Precomp[Precompilador]
        InstrDML[Instrucciones del DML]
        CompDML[Compilador del DML]
        CompAnfitrion[Compilador del lenguaje anfitrión]
        TransComp["Transacciones compiladas (programadas)"]
    end

    DDL --> CompDDL
    OP --> Proc
    ConsInt --> CompCons

    ProgApp --> Precomp
    Precomp --> InstrDML
    Precomp --> CompAnfitrion
    InstrDML --> CompDML
    CompDML --> TransComp
    CompAnfitrion --> TransComp
    UsPar --> TransComp

    subgraph Nucleo["Núcleo del SGBD (tiempo de ejecución)"]
        direction TB
        Catalogo[("Catálogo del sistema / Diccionario de datos")]
        Proc[Procesador de la BD en tiempo de ejecución]
        Gestor[Gestor de datos almacenados]
        Est["Estructuras de control de recuperación/concurrencia/respaldo"]
    end

    CompDDL --> Catalogo
    CompDML --> Catalogo
    Catalogo <--> CompCons
    Catalogo <--> Proc
    Proc --> Gestor
    Gestor --> Est

    BD[("Base de datos almacenada")]
    Gestor --> BD
```

No describe un SGBD específico, sino los módulos representativos de un SGBD en
general. El SGBD interactúa con el sistema operativo cada vez que necesita
acceder al disco (a la base de datos o al catálogo); si muchos usuarios
comparten el mismo sistema de cómputo, el sistema operativo programa esas
solicitudes junto con las de otros procesos. El SGBD también se comunica con
los compiladores de los lenguajes anfitriones, y suele ofrecer interfaces
amigables para los distintos tipos de usuario mencionados arriba.

## 5. Utilerías del sistema de base de datos

Además de los módulos anteriores, casi todos los SGBD ofrecen utilerías que
ayudan al DBA a manejar el sistema:

- **Carga:** Sirve para cargar en la base de datos archivos de datos ya
  existentes (por ejemplo, archivos de texto o secuenciales). Se le especifica
  el formato de origen y la estructura de destino, y la utilería adapta el
  formato automáticamente. Con la proliferación de SGBD, transferir datos de
  uno a otro se volvió algo común; existen incluso productos ("herramientas de
  conversión") que generan los programas de carga apropiados a partir de las
  descripciones de almacenamiento (esquemas internos) de origen y destino,
  como el sistema EXTRACT de Evolutionary Technologies.
- **Respaldo (backup):** Crea una copia de seguridad de la base de datos,
  típicamente volcándola completa a otro medio (históricamente, a cinta), para poder restaurarla ante un
  fallo catastrófico.
- **Reorganización de archivos:** modifica la organización física de los
  archivos de la base de datos para mejorar el rendimiento.
- **Vigilancia del rendimiento:** monitorea la utilización de la base de datos
  y le entrega estadísticas al DBA, que las usa por ejemplo para decidir si
  conviene reorganizar los archivos.

Puede haber otras utilerías para ordenar archivos, comprimir datos o vigilar
los accesos de los usuarios. Una particularmente útil en organizaciones
grandes es un **diccionario de datos expandido:** además de la información de
catálogo sobre esquemas y restricciones, guarda decisiones de diseño, normas
de uso, descripciones de los programas de aplicación e información sobre los
usuarios. A la combinación de catálogo y diccionario de datos, accesible tanto
para los usuarios como para el propio SGBD, se la llama **directorio de
datos** o **diccionario de datos activo**; si solo es accesible para los
usuarios y el DBA (y no para el software del SGBD), se lo llama **pasivo**.

## 6. Recursos de comunicaciones

El SGBD también interactúa con software de comunicaciones, que permite a
usuarios ubicados en lugares remotos acceder al sistema de base de datos desde
terminales, estaciones de trabajo o computadoras propias, a través de líneas
telefónicas, redes de larga distancia o comunicación satelital. Al sistema
integrado de SGBD y comunicación de datos se lo llama **sistema BD/DC**
(_database/data communications_).

Cuando un SGBD está físicamente disperso en varias máquinas (SGBD distribuido)
hacen falta redes de comunicaciones para conectarlas —con frecuencia redes de
área local (LAN), aunque pueden ser de otro tipo—. Se llama **arquitectura
cliente-servidor** a la organización en la que la aplicación corre en una
máquina (el **cliente**) y otra máquina (el **servidor**) se encarga del
almacenamiento y el acceso a los datos; los proveedores ofrecen distintas
combinaciones de clientes y servidores, por ejemplo un único servidor para
varios clientes.

---

## 7. Usuarios y responsabilidades

Distintos perfiles trabajan con una base de datos a lo largo de su ciclo de vida:

- **Analista de sistemas:** Se comunica con cada grupo de usuarios para
  entender qué información y qué procesos necesitan, y desarrolla y documenta
  la especificación integrada de esas necesidades.
- **Diseñadores de base de datos:** Eligen las estructuras apropiadas para
  representar la información especificada por el analista, para almacenarla en
  forma normalizada (garantizando integridad y consistencia) y para lograr un
  sistema eficiente; documentan el diseño.
- **Desarrolladores de aplicaciones:** Implementan el diseño de la base de
  datos y los programas de aplicación de acuerdo con la especificación, los
  prueban y depuran, y documentan su trabajo.
- **Administrador de Base de Datos (DBA):** Persona o grupo responsable del
  uso efectivo de la tecnología de base de datos en la organización (control
  del ciclo de vida, entrenamiento, mantenimiento). Suele dividirse en dos
  roles:
  - **Administrador lógico:** Participa en el desarrollo de la base y de las
    aplicaciones, asiste en el análisis de requerimientos, participa en el
    diseño y la creación de la base, desarrolla procedimientos para la
    integridad y la calidad de los datos, facilita los cambios a la
    estructura, evalúa su impacto sobre los usuarios, provee control de
    configuración, mantiene la documentación, establece estándares y mantiene
    el catálogo, y define quién puede proponer datos o modificaciones y con
    qué permisos. En detalle, sus tareas se agrupan en dos frentes:
    - **Manejar la estructura lógica de la base:** participar en el
      desarrollo de la base y de las aplicaciones; asistir en el análisis de
      requerimientos; participar en el diseño y la creación de la base;
      desarrollar procedimientos para la integridad y la calidad de los datos;
      facilitar los cambios a la estructura buscando soluciones que conformen
      a todos y evaluando su impacto en todos los usuarios; proveer control de
      configuración; estar preparado para los problemas posteriores a los
      cambios; y mantener la documentación.
    - **Gestionar la actividad con los datos:** establecer estándares en la
      base consistentes con la administración general de los datos;
      establecer y mantener el diccionario (catálogo); establecer quiénes
      pueden proponer datos o modificaciones y trabajar con ellos para
      determinar accesos, permisos y perfiles; desarrollar, documentar y
      ayudar al equipo a definir los procedimientos de _backup_ y
      recuperación; y publicar y mantener la documentación de los cambios en
      los estándares.
  - **Administrador físico:** maneja el sistema de gestión de base de datos en
    sí: genera informes de performance, investiga quejas de los usuarios,
    evalúa la necesidad de cambios en la estructura o el diseño de la
    aplicación, modifica la estructura de la base, evalúa e implementa nuevas
    funcionalidades del DBMS, hace _tuning_, e implementa y mantiene el
    diccionario de la base de datos (nombres, formatos, relaciones,
    referencias cruzadas entre datos y programas).
- **Usuarios finales:**
  - **Paramétricos:** consultan y actualizan la base usando transacciones
    predefinidas, para soportar consultas y actualizaciones estándar.
  - **Casuales:** acceden ocasionalmente y pueden necesitar información
    distinta cada vez; usan lenguajes de consulta sofisticados y navegadores
    (_browsers_).
  - **Sofisticados:** Tienen requerimientos complejos, cambiantes, y están
    familiarizados en detalle con las posibilidades del DBMS.

---

## 8. Cuándo NO usar un SGBD

No siempre conviene usar un sistema gestor de base de datos. Algunos casos en
los que puede no valer la pena:

- Si nadie en el equipo sabe qué son ni cómo usarlas (riesgo de _tuning_ y
  diseño malos, y de tener que reestructurar todo más adelante).
- Si la aplicación es simple, conocida, y no va a cambiar.
- En casos especiales con requisitos de tiempo de respuesta muy estrictos.
- Si no es un sistema multiusuario.
- Si la estructura de los datos es muy sencilla y estable, y las consultas
  están bien conocidas de antemano.

## 9. Seleccionando un Sistema de Gestión de Base de Datos

Al elegir un SGBD conviene evaluar, entre otras cosas:

- El tipo de base de datos y de usuarios (requerimientos de la estructura de
  datos, del lenguaje de acceso, cantidad de usuarios).
- Los requerimientos de privacidad, concurrencia y recuperación.
- El tipo y la frecuencia de reestructuración que debe soportar.
- El volumen y la localización de los datos donde son necesarios.
- Los requerimientos de _performance_.
- Las herramientas de monitoreo y administración disponibles.
- Cómo se implementan las restricciones (de dominio, _constraints_, índices,
  _triggers_, …).
- El **costo** (lo gratuito no es necesariamente barato: hay que considerar
  soporte y recursos).
- Los métodos de acceso que soporta: la mayoría de las herramientas
  cliente/servidor pueden conectarse a la mayoría de los RDBMS mediante
  _middleware_ nativo, o a través de ODBC.
- El manejo de las conexiones (_processes-per-client_, _threading_, o una
  combinación de ambos).
- La escalabilidad; cómo ampliar su capacidad si aumentan los datos, los
  usuarios o la concurrencia.
- El sistema operativo, la cantidad de procesadores y, en general, la
  plataforma disponible o posible (¿se puede conectar y/o comunicar con los
  sistemas existentes?).

Como referencia para comparar rendimiento entre productos existe el
**Transaction Processing Performance Council** ([www.tpc.org](https://www.tpc.org)),
que publica _benchmarks_ estandarizados.

## 10. Conectividad con bases de datos

### 10.1. ODBC - Open Database Connectivity

Interfaz que permite a los programas y aplicaciones acceder a bases de datos
SQL, independiente del SGBD subyacente. El servidor contiene las aplicaciones,
el manejador de _drivers_, y el SGBD. El **"data source"** es la estructura
que identifica la localización de la base de datos y del SGBD.

### 10.2. OLE DB - Object Linking and Embedding Database

Interfaz que permite a los programas y aplicaciones acceder tanto a bases de
datos relacionales (como ODBC) como no relacionales, usando funciones nativas
del SGBD. También es independiente del SGBD.

### 10.3. ADO - Active Data Object

Permite a los programadores acceder a los objetos OLE DB desde casi cualquier
lenguaje de programación. Es un modelo de objetos simple sobre OLE DB, e
independiente del SGBD.

### 10.4. JDBC

Permite a los programadores acceder a los objetos de la base de datos desde
Java. Es, igualmente, un modelo de objetos simple e independiente del SGBD.

---

## 11. Preguntas de repaso

1. ¿Cuáles son los elementos fundamentales en la arquitectura de un SGBD?
2. Nombrar por lo menos dos componentes del SGBD y explicar su función
   principal.
3. Explicar por lo menos dos diferencias entre un SGBD y un sistema manejador
   de archivos.
4. ¿Cuál es la diferencia entre un lenguaje procedural y uno no procedural?
   Dar un ejemplo de cada uno.
5. ¿Cuáles son las responsabilidades de un administrador físico de una base de
   datos?
6. ¿Cuáles son las funciones del DDL y del DML?
7. Describir brevemente el contenido del diccionario (catálogo) de una base de
   datos. ¿Cuándo, quién y cómo se define y se crea ese catálogo?
8. Indicar cuál de las siguientes afirmaciones es verdadera:
   - a) El catálogo de la base de datos no tiene información sobre usuarios.
   - b) Cada instancia de una base de datos cumple con todas las restricciones
     definidas en el catálogo.
   - c) El catálogo de la base de datos tiene información actualizada sobre la
     cantidad de filas de todas las tablas.
   - d) Todas las anteriores.
