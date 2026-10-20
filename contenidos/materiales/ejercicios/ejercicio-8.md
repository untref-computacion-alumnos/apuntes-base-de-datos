---
title: Práctica de Dependencias Funcionales
---

# Ejercicio 8

Para cada uno de los ejercicios siguientes:

- **a)** Determinar los atributos necesarios para resolver lo planteado.
- **b)** Determinar las dependencias funcionales entre esos atributos.

> No se solicita hacer las tablas, por lo tanto **no hay ID** (no se agregan
> identificadores artificiales).

Ver el apunte [](../../apuntes/06-dependencias-funcionales.md) para la teoría.

## Consignas

**1.** Se quiere mantener una base de datos para un campeonato. Se realiza uno
por año, con varios grupos de equipos que juegan entre sí. Un equipo tiene un
conjunto de jugadores, un capitán y un director técnico. Cada campeonato
consiste en un conjunto de partidos de equipos del mismo grupo, cada uno en un
estadio y en una fecha determinada. Se registra quién ganó cada partido. Al
finalizar el campeonato se determinan los equipos 1.º, 2.º y 3.º dentro de cada
grupo de acuerdo a la cantidad de partidos ganados.

**2.** En una biblioteca hay dos tipos de usuarios: sin carnet (solo pueden
realizar consultas en la sala de lecturas) y con carnet (pueden retirar libros
en préstamo por una semana). El material bibliográfico está compuesto por libros
y revistas. Estas últimas solo se pueden consultar en la sala de lecturas. No
olvidar que de todo el material puede haber varios ejemplares. Se requiere
registrar los préstamos para saber quién tiene el libro, cuándo lo va a devolver
y si quedan o no ejemplares del libro solicitado.

**3.** Los pilotos participan en distintas escuderías según la temporada. Para
seleccionar los pilotos, las escuderías consultan sus datos personales y cuántas
veces ganaron, en qué temporada y en qué circuitos. Los pilotos pueden correr en
distintas categorías. Según estas categorías se arman las competencias por
temporada. Para cada competencia se elige un circuito.

**4.** En una facultad es necesario conocer quién es el consejero de cada
estudiante. Los consejeros deben ser profesores titulares de alguna materia. Los
estudiantes eligen a su consejero. Cada materia tiene un solo titular. Al
comienzo de cada semestre el estudiante puede cambiar de consejero e
inscribirse en varias materias. Por lo menos una de esas materias debe ser
dictada por el departamento en el que es titular su consejero. Por lo tanto, es
necesario que el estudiante pueda conocer el departamento que dicta cada
materia. Se registran teléfono, dirección y fecha de nacimiento tanto de
profesores como de alumnos.

**5.** Explicitar las dependencias funcionales consideradas para esta empresa.
Una empresa de alquiler de vehículos desea implementar una base de datos con la
información de su negocio. Se tienen vehículos identificados por su número de
matrícula, y de los que se conoce su marca, color, modelo y año. Un contrato de
alquiler de vehículo está identificado por un número de contrato y se realiza en
una fecha dada entre un cliente y un vehículo, registrándose el período de
alquiler en días y el precio del servicio. Se considera que en una misma fecha
no se puede alquilar más de una vez el mismo vehículo al mismo cliente.

## Resoluciones

En todos los casos los atributos se identifican por su valor "natural" (nombre,
documento, fecha, etc.), porque no se agregan ID. Las DF que dependen de una
interpretación del enunciado se aclaran como **supuesto**.

### Ejercicio 1

Atributos: `anio` (identifica al campeonato), `grupo`, `equipo`, `jugador`,
`capitan`, `director_tecnico`, `equipo_local`, `equipo_visitante`, `estadio`,
`fecha`, `ganador`, `posicion`.

Dependencias funcionales:

- `fecha` $\to$ `anio` (cada fecha pertenece a un único campeonato).
- `equipo, anio` $\to$ `grupo` (en cada campeonato un equipo juega en un solo
  grupo).
- `equipo, anio` $\to$ `capitan, director_tecnico` (**supuesto**: pueden
  cambiar de un año a otro).
- `jugador, anio` $\to$ `equipo` (en un campeonato un jugador juega para un
  solo equipo).
- `estadio, fecha` $\to$ `equipo_local, equipo_visitante, ganador` (en un
  estadio y una fecha se juega un solo partido).
- `equipo_local, fecha` $\to$ `estadio, equipo_visitante` y
  `equipo_visitante, fecha` $\to$ `estadio, equipo_local` (un equipo juega a lo
  sumo un partido por fecha).
- `anio, grupo, posicion` $\to$ `equipo` y `anio, equipo` $\to$ `posicion`
  (solo para los tres primeros de cada grupo).

> `posicion` es un dato **derivable** (se calcula contando los partidos
> ganados), así que podría no almacenarse. Que los dos equipos de un partido
> sean del mismo grupo es una restricción de integridad, no una DF.

### Ejercicio 2

Atributos: `dni` (del usuario), `nombre`, `direccion`, `telefono`,
`nro_carnet`, `codigo_material`, `titulo`, `autor`, `tipo_material` (libro o
revista), `nro_ejemplar`, `fecha_prestamo`, `fecha_devolucion`.

Dependencias funcionales:

- `dni` $\to$ `nombre, direccion, telefono`.
- `nro_carnet` $\to$ `dni` (y `dni` $\to$ `nro_carnet` para los usuarios que
  tienen carnet; los que no tienen, no aparecen en los préstamos).
- `codigo_material` $\to$ `titulo, autor, tipo_material`.
- `codigo_material, nro_ejemplar, fecha_prestamo` $\to$ `nro_carnet,
  fecha_devolucion` (un ejemplar se presta a una sola persona por vez).
- `fecha_prestamo` $\to$ `fecha_devolucion` (el préstamo es por una semana: la
  devolución se puede **calcular**).

> Que las revistas no se presten (`tipo_material = 'revista'`) y que solo los
> usuarios con carnet retiren libros son restricciones, no DF. La cantidad de
> ejemplares disponibles se obtiene contando los ejemplares sin préstamo
> abierto, así que no se almacena.

### Ejercicio 3

Atributos: `piloto`, `fecha_nacimiento`, `nacionalidad` (datos personales),
`escuderia`, `temporada`, `categoria`, `competencia`, `circuito`, `ganador`.

Dependencias funcionales:

- `piloto` $\to$ `fecha_nacimiento, nacionalidad`.
- `piloto, temporada, categoria` $\to$ `escuderia` (en una temporada y
  categoría el piloto corre para una sola escudería).
- `competencia, temporada` $\to$ `categoria, circuito` (cada competencia de la
  temporada es de una categoría y se corre en un circuito).
- `competencia, temporada` $\to$ `ganador`.

> Cuántas veces ganó un piloto, en qué temporadas y en qué circuitos se obtiene
> a partir de `ganador`; no hace falta guardarlo aparte. La participación de un
> piloto en una competencia (`piloto, competencia, temporada`) no tiene DF: todo
> es clave.

### Ejercicio 4

Atributos: `estudiante`, `profesor`, `materia`, `departamento`, `semestre`,
`consejero`, `tel_est`, `dir_est`, `fnac_est` (teléfono, dirección y fecha de
nacimiento del estudiante) y `tel_prof`, `dir_prof`, `fnac_prof` (ídem del
profesor; se distinguen porque son atributos distintos).

Dependencias funcionales:

- `estudiante` $\to$ `tel_est, dir_est, fnac_est`.
- `profesor` $\to$ `tel_prof, dir_prof, fnac_prof`.
- `materia` $\to$ `profesor` (cada materia tiene un solo titular).
- `materia` $\to$ `departamento` (el departamento que dicta la materia).
- `estudiante, semestre` $\to$ `consejero` (el consejero puede cambiar cada
  semestre).
- `profesor` $\to$ `departamento` (**supuesto**: el enunciado habla de "el
  departamento en el que es titular su consejero", o sea que un profesor es
  titular en un solo departamento).

> La inscripción `estudiante, semestre, materia` no tiene DF (un estudiante se
> inscribe en varias materias). Que el consejero sea titular de alguna materia
> y que al menos una de las materias sea del departamento del consejero son
> restricciones de integridad, no DF.

### Ejercicio 5

Atributos: `matricula`, `marca`, `color`, `modelo`, `anio`, `nro_contrato`,
`fecha`, `cedula` (del cliente), `periodo`, `precio`.

Dependencias funcionales:

- `matricula` $\to$ `marca, color, modelo, anio`
- `nro_contrato` $\to$ `fecha, cedula, matricula, periodo, precio`
- `fecha, cedula, matricula` $\to$ `nro_contrato` (por la restricción de que en
  una misma fecha no se alquila más de una vez el mismo vehículo al mismo
  cliente)

Si además se registraran los datos del cliente, se agregaría
`cedula` $\to$ `nombre, direccion, telefono`.
