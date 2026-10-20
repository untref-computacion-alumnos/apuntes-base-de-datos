---
title: Parcial de Normalización — Tema 3
---

# Parcial de Normalización: Tema 3

Consignas del Tema 3 del parcial de normalización (2025). Ver los apuntes
[](../../apuntes/06-dependencias-funcionales.md) y
[](../../apuntes/07-descomposicion-y-formas-normales.md) para la teoría.

## Consignas

**1.** Sea $R(A_1, A_2, A_3, A_4, A_5)$ y

$$
F = \{A_2 \to A_4,\ A_1 \to A_2A_3,\ A_3A_4 \to A_5,\ A_2A_5 \to A_1\}
$$

Y sea $R_1(A_2, A_5, A_1)$, $R_2(A_4, A_2)$, $R_3(A_3, A_5, A_4)$ una
descomposición de $R$.

- **a)** ¿Es sin pérdida de dependencias?
- **b)** ¿Es sin pérdida de información?
- **c)** ¿En qué forma normal se encuentra?

**2.** Siendo $R(A, B, C, D, E)$ y

$$
F = \{A \to C,\ B \to E,\ CE \to B,\ C \to D\}
$$

- **a)** Llevar a 3FN sin pérdida de información y sin pérdida de dependencias.
- **b)** Las tablas resultantes, ¿están en FNBC?

Justificar cada paso.

---

## Resolución

Se sigue el orden de [](../ejercicios/metodo-normalizacion.md): clausuras →
clave → forma normal → recubrimiento minimal → descomposición →
verificaciones.

### Ejercicio 1

**Clausura de cada atributo**

- $A_1^+ = A_1A_2A_3$ (por $A_1 \to A_2A_3$); luego $A_2 \to A_4$ agrega $A_4$;
  luego $A_3A_4 \to A_5$ agrega $A_5$: $A_1^+ = A_1A_2A_3A_4A_5 = R$
- $A_2^+ = A_2A_4$
- $A_3^+ = A_3$
- $A_4^+ = A_4$
- $A_5^+ = A_5$

Y de los conjuntos que no contienen a $A_1$:

- $A_2A_3^+ = A_2A_3A_4A_5A_1 = R$ (por $A_2 \to A_4$, $A_3A_4 \to A_5$ y
  $A_2A_5 \to A_1$)
- $A_2A_5^+ = A_2A_5A_1A_4A_3 = R$ (por $A_2A_5 \to A_1$, $A_1 \to A_2A_3$ y
  $A_2 \to A_4$)

**Claves candidatas.** $A_1$ es superclave y tiene un solo atributo: es clave.
Una clave sin $A_1$ necesita a $A_2$ (el único modo de generarlo es desde
$A_1$), y $A_2$ solo no alcanza ($A_2^+ = A_2A_4$). Probando $A_2$ con cada otro
atributo, $A_2A_3$ y $A_2A_5$ son superclaves (ver arriba) y minimales
($A_3^+ = A_3$ y $A_5^+ = A_5$), mientras que $A_2A_4$ no lo es. Las **claves
candidatas** son:

$$
A_1,\quad A_2A_3,\quad A_2A_5
$$

Atributos que forman parte de alguna clave: $A_1, A_2, A_3, A_5$. Atributo no clave: $A_4$.

#### a) ¿Es sin pérdida de dependencias?

Las DF que quedan en cada tabla (además de las triviales) son:

- $R_1(A_2, A_5, A_1)$: $L_1 = \{A_1 \to A_2,\ A_1 \to A_5,\ A_2A_5 \to A_1\}$
- $R_2(A_4, A_2)$: $L_2 = \{A_2 \to A_4\}$
- $R_3(A_3, A_5, A_4)$: $L_3 = \{A_3A_4 \to A_5\}$

Unión: $L' = L_1 \cup L_2 \cup L_3$. Se verifica cada DF de $F$ con
clausuras **sobre $L'$**:

- $A_2 \to A_4$, $A_3A_4 \to A_5$, $A_2A_5 \to A_1$: están en $L'$. ✔
- $A_1 \to A_2A_3$: $A_1^+ = A_1A_2A_5A_4$ (por $A_1 \to A_2$, $A_1 \to A_5$ y
  $A_2 \to A_4$), **no contiene a $A_3$**. ✘

**Conclusión:** la descomposición **tiene pérdida de dependencias** (se pierde
$A_1 \to A_3$).

#### b) ¿Es sin pérdida de información?

_Tableau_ (columnas $A_1 \dots A_5$):

|       | $A_1$    | $A_2$    | $A_3$    | $A_4$    | $A_5$    |
| ----- | -------- | -------- | -------- | -------- | -------- |
| $R_1$ | $a_1$    | $a_2$    | $b_{13}$ | $b_{14}$ | $a_5$    |
| $R_2$ | $b_{21}$ | $a_2$    | $b_{23}$ | $a_4$    | $b_{25}$ |
| $R_3$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $a_5$    |

**$A_2 \to A_4$.** Las filas 1 y 2 tienen $a_2$ en $A_2$, entonces la fila 1
toma $a_4$ en $A_4$:

|       | $A_1$    | $A_2$    | $A_3$    | $A_4$ | $A_5$    |
| ----- | -------- | -------- | -------- | ----- | -------- |
| $R_1$ | $a_1$    | $a_2$    | $b_{13}$ | $a_4$ | $a_5$    |
| $R_2$ | $b_{21}$ | $a_2$    | $b_{23}$ | $a_4$ | $b_{25}$ |
| $R_3$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$ | $a_5$    |

**Las demás.** $A_1 \to A_2A_3$: solo la fila 1 tiene $a_1$. $A_3A_4 \to A_5$:
ningún par de filas coincide en $A_3$. $A_2A_5 \to A_1$: las filas 1 y 2
coinciden en $A_2$ pero no en $A_5$ ($a_5$ contra $b_{25}$). No se pueden
aplicar y no hay más cambios.

**Conclusión:** no queda ninguna fila con todas "$a$", entonces la
descomposición **tiene pérdida de información**.

#### c) ¿En qué forma normal se encuentra?

- **$R$:** $A_2 \to A_4$ es una dependencia parcial ($A_4$, no clave, depende
  solo de una parte de la clave $A_2A_3$). Está en **1FN**.
- **$R_1(A_1, A_2, A_5)$:** claves $A_1$ y $A_2A_5$. Los antecedentes de sus
  DF ($A_1$ y $A_2A_5$) son superclave: **FNBC**.
- **$R_2(A_2, A_4)$:** clave $A_2$ y la DF es $A_2 \to A_4$: **FNBC**.
- **$R_3(A_3, A_4, A_5)$:** clave $A_3A_4$ y la DF es $A_3A_4 \to A_5$:
  **FNBC**.

Las tres tablas están en FNBC, pero la descomposición no sirve igual: pierde
información y dependencias.

### Ejercicio 2

**Clausura de cada atributo**

- $A^+ = AC$, y luego $C \to D$: $A^+ = ACD$
- $B^+ = BE$
- $C^+ = CD$
- $D^+ = D$
- $E^+ = E$

Y de los conjuntos:

- $CE^+ = CEBD$ (por $CE \to B$ y $C \to D$)
- $AB^+ = ABCDE$
- $AE^+ = AECBD$

**Claves candidatas.** $A$ no aparece en ningún consecuente: está en toda
clave. Se arma $AB^+$ paso a paso:

- $AB^+ = AB$
- $AB^+ = ABC$ (por $A \to C$)
- $AB^+ = ABCD$ (por $C \to D$)
- $AB^+ = ABCDE$ (por $B \to E$)

$AB$ es superclave y es minimal ($A^+ = ACD$ y $B^+ = BE$ no alcanzan). Con $AE$:

- $AE^+ = AE$
- $AE^+ = AEC$ (por $A \to C$)
- $AE^+ = AECB$ (por $CE \to B$)
- $AE^+ = AECBD$ (por $C \to D$)

$AE$ también es superclave y minimal ($A^+ = ACD$ y $E^+ = E$ no alcanzan). Las
**claves candidatas** son $AB$ y $AE$. Atributos que forman parte de alguna clave: $A, B, E$. No clave:
$C, D$.

**Forma normal de $R$.** $A \to C$ es una dependencia parcial ($C$ no clave
depende de una parte de la clave $AB$): $R$ está en **1FN**.

#### a) 3FN sin pérdida de información ni de dependencias

Se usa el algoritmo de síntesis (sección 5.3 del apunte).

**1. Recubrimiento minimal.** Los consecuentes ya son simples. En $CE \to B$
no hay atributos extraños ($C^+ = CD$ y $E^+ = E$ no contienen a $B$). Ninguna
DF es redundante:

- sin $A \to C$: $A^+ = A$
- sin $B \to E$: $B^+ = B$
- sin $CE \to B$: $CE^+ = CED$
- sin $C \to D$: $C^+ = C$

$F$ ya es minimal.

**2. Un esquema por cada antecedente** (agrupando las DF con el mismo
antecedente):

- $A \to C$ → $(A, C)$
- $B \to E$ → $(B, E)$
- $CE \to B$ → $(C, E, B)$
- $C \to D$ → $(C, D)$

Como $(B, E) \subseteq (C, E, B)$, se la elimina por redundante.

**3. Clave.** Ninguna tabla contiene una clave de $R$ ($AB$ o $AE$), así que se
agrega una con la clave:

```text
R1(A, C)        F1 = {A → C}
R2(B, C, E)     F2 = {B → E, CE → B}
R3(C, D)        F3 = {C → D}
R4(A, B)        F4 = {triviales}
```

**Sin pérdida de dependencias.** Cada DF de $F$ quedó dentro de una tabla
($A \to C$ en $R_1$; $B \to E$ y $CE \to B$ en $R_2$; $C \to D$ en $R_3$). ✔

**Sin pérdida de información** (_tableau_, el algoritmo lo garantiza pero se
verifica):

|       | A        | B        | C        | D        | E        |
| ----- | -------- | -------- | -------- | -------- | -------- |
| $AC$  | $a_1$    | $b_{12}$ | $a_3$    | $b_{14}$ | $b_{15}$ |
| $BCE$ | $b_{21}$ | $a_2$    | $a_3$    | $b_{24}$ | $a_5$    |
| $CD$  | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $b_{35}$ |
| $AB$  | $a_1$    | $a_2$    | $b_{43}$ | $b_{44}$ | $b_{45}$ |

**$A \to C$.** Las filas 1 y 4 tienen $a_1$ en $A$, entonces la fila 4 toma
$a_3$ en $C$:

|       | A        | B        | C        | D        | E        |
| ----- | -------- | -------- | -------- | -------- | -------- |
| $AC$  | $a_1$    | $b_{12}$ | $a_3$    | $b_{14}$ | $b_{15}$ |
| $BCE$ | $b_{21}$ | $a_2$    | $a_3$    | $b_{24}$ | $a_5$    |
| $CD$  | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $b_{35}$ |
| $AB$  | $a_1$    | $a_2$    | $a_3$    | $b_{44}$ | $b_{45}$ |

**$C \to D$.** Las cuatro filas tienen $a_3$ en $C$, entonces todas toman $a_4$
en $D$:

|       | A        | B        | C        | D        | E        |
| ----- | -------- | -------- | -------- | -------- | -------- |
| $AC$  | $a_1$    | $b_{12}$ | $a_3$    | $a_4$    | $b_{15}$ |
| $BCE$ | $b_{21}$ | $a_2$    | $a_3$    | $a_4$    | $a_5$    |
| $CD$  | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $b_{35}$ |
| $AB$  | $a_1$    | $a_2$    | $a_3$    | $a_4$    | $b_{45}$ |

**$B \to E$.** Las filas 2 y 4 tienen $a_2$ en $B$, entonces la fila 4 toma
$a_5$ en $E$:

|       | A        | B        | C        | D        | E        |
| ----- | -------- | -------- | -------- | -------- | -------- |
| $AC$  | $a_1$    | $b_{12}$ | $a_3$    | $a_4$    | $b_{15}$ |
| $BCE$ | $b_{21}$ | $a_2$    | $a_3$    | $a_4$    | $a_5$    |
| $CD$  | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $b_{35}$ |
| $AB$  | $a_1$    | $a_2$    | $a_3$    | $a_4$    | $a_5$    |

La fila $AB$ quedó con todas "$a$": **sin pérdida de información**. ✔

#### b) Las tablas resultantes, ¿están en FNBC?

- $R_1(A, C)$ con $A \to C$: la clave es $A$. **FNBC**. ✔
- $R_3(C, D)$ con $C \to D$: la clave es $C$. **FNBC**. ✔
- $R_4(A, B)$: solo triviales. **FNBC**. ✔
- $R_2(B, C, E)$ con $B \to E$ y $CE \to B$: sus claves son $CE$ y $BC$
  ($BC^+ = BCE$ por $B \to E$). En $B \to E$ el antecedente $B$ **no es
  superclave** de $R_2$. **No está en FNBC.** ✘ Sí está en 3FN, porque $E$
  forma parte de una clave ($CE$).

Si se partiera $R_2$ en $(B, E)$ y $(B, C)$ para llegar a FNBC, se perdería
$CE \to B$. Es el caso típico de una relación que se puede llevar a 3FN sin
perder nada, pero a FNBC solo a costa de dependencias.
