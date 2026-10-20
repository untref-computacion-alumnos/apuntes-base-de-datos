---
title: Instructivo de formas normales
---

# Instructivo: cómo saber en qué forma normal está una relación y cómo llevarla a otra

Guía corta para usar en los ejercicios. Para el orden completo de resolución
(clausuras, minimal, tableau) ver [](metodo-normalizacion.md).

## Vocabulario mínimo

- **Superclave:** conjunto de atributos cuya clausura da **todos** los
  atributos de la relación.
- **Clave candidata:** superclave a la que no se le puede sacar ningún atributo.
- **Atributo clave:** el que forma parte de **alguna** clave candidata.
  **Atributo no clave:** el que no está en ninguna.
- **DF no trivial:** $X \to A$ donde $A$ no está en $X$. Las triviales se
  ignoran.

## Parte 1. ¿En qué forma normal está?

### Paso 0: calcular las claves

1. Los atributos que **no aparecen a la derecha** de ninguna DF están en toda
   clave.
2. Calcular la clausura de ese conjunto. Si da todo, es clave. Si no, agregarle
   atributos de a uno.
3. Verificar que no se le pueda sacar ninguno.

### Paso 1: 1FN

¿Todos los valores son **atómicos** (sin listas ni grupos repetidos en una
celda)? En los ejercicios de dependencias funcionales casi siempre se asume
que sí. Si no, no está ni en 1FN.

### Paso 2: 2FN

> **Pregunta:** ¿hay una DF donde un atributo **no clave** depende de **una
> parte** de una clave?

- **Sí** → **no está en 2FN** → está en **1FN**. Se escribe la DF culpable
  (ejemplo: "$B \to D$: $D$ depende solo de $B$, que es parte de la clave
  $AB$").
- **No** → pasa a 2FN.

Atajo: si **todas las claves tienen un solo atributo**, no puede haber
dependencias parciales, así que **está en 2FN**.

### Paso 3: 3FN

> **Pregunta:** para cada DF $X \to A$, ¿se cumple **al menos una** de estas?
> 1. $X$ es superclave.
> 2. $A$ forma parte de alguna clave.

- **Hay una DF que no cumple ninguna** → **no está en 3FN** → está en **2FN**.
  Es típicamente una dependencia **transitiva** ($A \to C \to D$ con $C$ no
  clave).
- **Todas cumplen alguna** → pasa a 3FN.

### Paso 4: FNBC

> **Pregunta:** para cada DF $X \to A$ no trivial, ¿$X$ es superclave?

- **Hay una que no** → **no está en FNBC** → está en **3FN**.
- **Todas sí** → está en **FNBC**.

### Resumen en una tabla

| Si encuentro... | Entonces la relación está en... |
|---|---|
| Un no clave que depende de **parte** de una clave | 1FN |
| Una DF con $X$ no superclave y $A$ no clave (**transitiva**) | 2FN |
| Una DF con $X$ no superclave pero $A$ sí forma parte de una clave | 3FN |
| Todos los antecedentes son superclave | FNBC |

Se corta en el **primer** problema que aparezca, en este orden. Cada forma
normal incluye a la anterior: FNBC ⊂ 3FN ⊂ 2FN ⊂ 1FN.

## Parte 2. ¿Cómo la llevo a la siguiente?

Siempre se hace lo mismo: **sacar el problema a una tabla nueva**. Cada vez
que se parte, hay que verificar que la partición sea **sin pérdida de
información**: la intersección de las dos tablas tiene que determinar a una de
ellas.

### De 1FN a 2FN (eliminar dependencias parciales)

Para cada DF $X \to A$ con $X$ parte de una clave y $A$ no clave:

1. Crear una tabla nueva con $X$ y todo lo que $X$ determina: $(X, A, \dots)$.
2. En la tabla original **quitar $A$** (queda $X$ como clave foránea).
3. Repetir hasta que no queden parciales.

### De 2FN a 3FN (eliminar dependencias transitivas)

Para cada DF $X \to A$ con $X$ no superclave y $A$ no clave:

1. Crear una tabla nueva con $X$ y lo que determina: $(X, A, \dots)$.
2. En la original **quitar $A$**.
3. Repetir.

**Alternativa directa (síntesis):** calcular el recubrimiento minimal,
agrupar las DF por antecedente, una tabla por grupo, y agregar una tabla con
la clave si ninguna la contiene. Esta forma **nunca pierde dependencias**.

### De 3FN a FNBC

Si se llegó a 3FN por síntesis, se aplica esto solo a las tablas resultantes
que no estén en FNBC. Para cada DF $X \to A$ con $X$ no superclave:

1. $R_1 = X^+$ (el antecedente con todo lo que determina).
2. $R_2 = R - (X^+ - X)$ (el antecedente con los atributos que **no**
   determina).
3. Repetir con la tabla que siga teniendo una DF que viola la FNBC.

> **Ojo:** a FNBC a veces **solo se llega perdiendo una dependencia**. Hay que
> avisarlo siempre: se verifica con la unión de las DF de las tablas
> resultantes ($L'$) calculando la clausura de cada DF original.

### Al terminar, siempre verificar

- **Sin pérdida de información:** intersección determina una de las tablas
  (si son dos) o _tableau_ (si son tres o más).
- **Sin pérdida de dependencias:** cada DF original se puede obtener de $L'$.
- **Forma normal de cada tabla final:** repetir la Parte 1 sobre cada una.

## Ejemplo 1: de 1FN a FNBC sin perder nada

$R(A, B, C, D, E)$ con $F = \{AB \to C,\ B \to D,\ C \to E\}$.

**Clave.** $A$ y $B$ no aparecen a la derecha. $AB^+$: $AB \to C$ agrega $C$,
$B \to D$ agrega $D$, $C \to E$ agrega $E$: $AB^+ = R$. $A^+ = A$ y $B^+ = BD$
no alcanzan. **Clave: $AB$.** Atributos no clave: $C, D, E$.

**Forma normal.**

- 2FN: $B \to D$: $D$ (no clave) depende de $B$, que es parte de la clave
  $AB$. **Dependencia parcial → no está en 2FN → está en 1FN.**

**Llevarla a 2FN.** Se saca $B \to D$:

- $R_1(B, D)$
- $R_2(A, B, C, E)$ con $\{AB \to C,\ C \to E\}$

**Forma normal de $R_2$.** Clave $AB$. Sin parciales: 2FN. Pero $C \to E$:
$C$ no es superclave y $E$ no es clave (**transitiva** $AB \to C \to E$) →
está en 2FN, **no en 3FN**.

**Llevarla a 3FN.** Se saca $C \to E$:

- $R_{21}(C, E)$
- $R_{22}(A, B, C)$

**Resultado**

```text
R1(B, D)       F = {B → D}        clave B
R21(C, E)      F = {C → E}        clave C
R22(A, B, C)   F = {AB → C}       clave AB
```

Las tres tienen un único antecedente que es su clave: **FNBC**. Se conservan
las tres DF y cada partición fue sin pérdida de información
($B$ determina a $R_1$; $C$ determina a $R_{21}$).

## Ejemplo 2: está en 3FN pero no en FNBC

$R(A, B, C)$ con $F = \{AB \to C,\ C \to B\}$.

**Claves.** $AB^+ = ABC$, $AC^+ = ACB$ ($C \to B$). $A$ solo no alcanza. Claves:
$AB$ y $AC$. Todos los atributos forman parte de alguna clave.

**Forma normal.**

- Sin no clave: no hay parciales ni transitivas → 2FN.
- 3FN: $C \to B$: $C$ no es superclave, pero $B$ forma parte de una clave
  ($AB$) → se cumple la condición 2. $AB \to C$: $AB$ es superclave. **3FN.**
- FNBC: en $C \to B$, $C$ no es superclave → **no está en FNBC**.

**Llevarla a FNBC.** Violación: $C \to B$. $R_1 = C^+ = (C, B)$ y
$R_2 = R - \{B\} = (A, C)$. Intersección $C \to CB$: sin pérdida de
información. $R_1$ (clave $C$) y $R_2$ (solo triviales) están en FNBC.

**Dependencias.** $L' = \{C \to B\}$. $AB \to C$: $AB^+ = AB$, no contiene a
$C$. **Se pierde $AB \to C$**: es el caso donde llegar a FNBC cuesta una
dependencia.
