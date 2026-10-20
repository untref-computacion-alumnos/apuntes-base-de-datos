---
title: Parcial de Normalización — Tema 1
---

# Parcial de Normalización: Tema 1

Consignas del Tema 1 del parcial de normalización (2025). Ver los apuntes
[](../../apuntes/06-dependencias-funcionales.md) y
[](../../apuntes/07-descomposicion-y-formas-normales.md) para la teoría.

## Consignas

**1.** Sea $R(A, B, C, D, E)$ y

$$
F = \{A \to E,\ A \to C,\ C \to D,\ AC \to B\}
$$

Llevar a 3FNBC sin pérdida de información.

**2.** Sea $T = (A, B, C, D, E, F, G)$ y

$$
L = \{A \to C,\ F \to D,\ B \to FG,\ AE \to C,\ AB \to E\}
$$

- **a)** ¿En qué forma normal se encuentra?
- **b)** Sea $T_1 = (A, B, C)$, $T_2 = (B, F, G)$ y $T_3 = (A, D, E)$ una
  descomposición de $T$:
  - **b1)** ¿Es sin pérdida de información?
  - **b2)** ¿Es sin pérdida de dependencias?

Justificar cada paso.

---

## Resolución

Todos los ejercicios se resuelven con el mismo orden: **clausuras de cada
atributo → recubrimiento minimal → clave → forma normal → descomposición →
verificación** (ver [](../ejercicios/metodo-normalizacion.md)).

> "3FNBC" se interpreta como FNBC (forma normal de Boyce-Codd).

### Ejercicio 1

**Clausura de cada atributo**

- $A^+ = ACE$ (por $A \to E$ y $A \to C$)
- $B^+ = B$
- $C^+ = CD$
- $D^+ = D$
- $E^+ = E$

$AC^+ = ABCDE$ (por $A \to E$, $AC \to B$ y $C \to D$): es superclave, pero no
clave candidata, porque $A$ solo ya alcanza.

**Recubrimiento minimal.** En $AC \to B$ el atributo $C$ es **extraño**:
$A^+$ ya contiene a $C$, así que $A \to B$ dice lo mismo. Las demás
dependencias ya tienen consecuente simple y ninguna se puede deducir de las
otras, por lo tanto:

$$
F_m = \{A \to B,\ A \to C,\ A \to E,\ C \to D\}
$$

**Clave candidata.** $A$ no aparece en ningún consecuente, así que está en toda
clave. Se arma $A^+$ paso a paso:

- $A^+ = A$
- $A^+ = ABCE$ (por $A \to B$, $A \to C$ y $A \to E$)
- $A^+ = ABCDE$ (por $C \to D$, ya que $C$ entró en el paso anterior)

$A^+ = R$, entonces $A$ es **superclave**, y como tiene un solo atributo es la
**única clave candidata**. Los atributos no clave son $B, C, D, E$.

**Forma normal.** Como $A \to C$ y $C \to D$, $D$ depende de $A$ a través de
$C$ (transitividad), y $C$ no es superclave: $R$ **no está en 3FN**. Tampoco en FNBC. Como la clave es de un solo atributo no hay
dependencias parciales: está en **2FN**.

**Descomposición.** Se separan las DF por antecedente:

- $A \to B,\ A \to C,\ A \to E$ (el antecedente $A$ es la clave)
- $C \to D$ (el antecedente $C$ **no** es clave: es la que molesta)

Se agrupan las DF con el mismo antecedente y se crea una relación para cada
grupo:

$$
F' = \{A \to BCE,\ C \to D\}
\qquad
R_1(A, B, C, E),\ R_2(C, D)
$$

- $R_1$: la única DF es $A \to BCE$ y $A$ es su clave: **FNBC**.
- $R_2$: la única DF es $C \to D$ y $C$ es su clave: **FNBC**.

**Sin pérdida de información.** La clave de $R$ ($A$) está contenida en
$R_1$, y además $R_1 \cap R_2 = C$ con $C \to D$, o sea que la intersección
determina a $R_2$ completa (teorema de la sección 2.1 del apunte). Por lo
tanto la descomposición es **sin pérdida de información**.

(También se conservan las dependencias: $A \to B, C, E$ están en $R_1$ y
$C \to D$ en $R_2$.)

```text
R1(A, B, C, E)    F1 = {A → B, A → C, A → E}
R2(C, D)          F2 = {C → D}
```

### Ejercicio 2

**Clausura de cada atributo**

- $A^+ = AC$
- $B^+ = BFG$ y, como $F \to D$, $B^+ = BDFG$
- $C^+ = C$
- $D^+ = D$
- $E^+ = E$
- $F^+ = FD$
- $G^+ = G$

Y de los conjuntos:

- $AE^+ = ACE$
- $AB^+ = ABCEFGD$

**Clave candidata.** $A$ y $B$ no aparecen en ningún consecuente, así que
están en toda clave. Se arma $AB^+$ paso a paso:

- $AB^+ = AB$
- $AB^+ = ABCEFG$ (por $A \to C$, $B \to FG$ y $AB \to E$)
- $AB^+ = ABCDEFG$ (por $F \to D$, ya que $F$ entró en el paso anterior)

$AB$ es superclave. Para ver que es **minimal** (que es clave y no solo
superclave) se prueba con cada parte:

- $A^+ = AC$: no tiene todos los atributos, no es superclave.
- $B^+ = BDFG$: no tiene todos los atributos, no es superclave.

La **única clave candidata** es $AB$. Los atributos no clave son
$C, D, E, F, G$.

**a) ¿En qué forma normal se encuentra?**

- $A \to C$: $C$ (no clave) depende solo de una parte de la clave ($A$).
- $B \to FG$: $F$ y $G$ (no clave) dependen solo de una parte de la clave
  ($B$).

Hay **dependencias parciales**, por lo tanto no está en 2FN. $T$ está en
**1FN**. (Además hay una transitiva, $B \to F \to D$.)

**b1) ¿Es sin pérdida de información?**

Se usa el _tableau_ porque son tres tablas. Se completa con "$a_j$" cuando la
columna $j$ está en la tabla y con "$b_{ij}$" cuando no:

|       | A        | B        | C        | D        | E        | F        | G        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| $ABC$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $b_{16}$ | $b_{17}$ |
| $BFG$ | $b_{21}$ | $a_2$    | $b_{23}$ | $b_{24}$ | $b_{25}$ | $a_6$    | $a_7$    |
| $ADE$ | $a_1$    | $b_{32}$ | $b_{33}$ | $a_4$    | $a_5$    | $b_{36}$ | $b_{37}$ |

Se aplican las DF de a una:

**$B \to FG$.** Las filas 1 y 2 tienen $a_2$ en $B$, entonces en $F$ y $G$ la
fila 1 pasa a tener los valores de la fila 2 ($a_6$ y $a_7$):

|       | A        | B        | C        | D        | E        | F        | G        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| $ABC$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $a_6$    | $a_7$    |
| $BFG$ | $b_{21}$ | $a_2$    | $b_{23}$ | $b_{24}$ | $b_{25}$ | $a_6$    | $a_7$    |
| $ADE$ | $a_1$    | $b_{32}$ | $b_{33}$ | $a_4$    | $a_5$    | $b_{36}$ | $b_{37}$ |

**$A \to C$.** Las filas 1 y 3 tienen $a_1$ en $A$, entonces la fila 3 toma
$a_3$ en $C$:

|       | A        | B        | C        | D        | E        | F        | G        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| $ABC$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $a_6$    | $a_7$    |
| $BFG$ | $b_{21}$ | $a_2$    | $b_{23}$ | $b_{24}$ | $b_{25}$ | $a_6$    | $a_7$    |
| $ADE$ | $a_1$    | $b_{32}$ | $a_3$    | $a_4$    | $a_5$    | $b_{36}$ | $b_{37}$ |

**$F \to D$.** Las filas 1 y 2 tienen $a_6$ en $F$, pero en $D$ las dos tienen
"$b$": se igualan ($b_{24}$ pasa a ser $b_{14}$), sin que aparezca ninguna "$a$":

|       | A        | B        | C        | D        | E        | F        | G        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| $ABC$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $a_6$    | $a_7$    |
| $BFG$ | $b_{21}$ | $a_2$    | $b_{23}$ | $b_{14}$ | $b_{25}$ | $a_6$    | $a_7$    |
| $ADE$ | $a_1$    | $b_{32}$ | $a_3$    | $a_4$    | $a_5$    | $b_{36}$ | $b_{37}$ |

**$AE \to C$ y $AB \to E$.** Ningún par de filas coincide en $AE$ ni en $AB$,
así que no se pueden aplicar. No hay más cambios posibles.

**Conclusión:** no queda ninguna fila con todas "$a$", entonces la
descomposición **tiene pérdida de información**.

**b2) ¿Es sin pérdida de dependencias?**

Las DF que quedan en cada tabla (además de las triviales) son:

- $T_1(A, B, C)$: $L_1 = \{A \to C\}$
- $T_2(B, F, G)$: $L_2 = \{B \to FG\}$
- $T_3(A, D, E)$: $L_3 = \emptyset$ (no hay DF no triviales: $A^+ = AC$,
  $D^+ = D$, $E^+ = E$)

Unión: $L' = L_1 \cup L_2 \cup L_3 = \{A \to C,\ B \to FG\}$.

Se verifica si cada DF de $L$ se puede obtener de $L'$ calculando clausuras
**con $L'$**:

- $A \to C$ y $B \to FG$: están en $L'$. ✔
- $F \to D$: $F^+ = F$, **no contiene a $D$**. ✘
- $AE \to C$: $AE^+ = ACE$, contiene a $C$. ✔
- $AB \to E$: $AB^+ = ABCFG$, **no contiene a $E$**. ✘

**Conclusión:** la descomposición **tiene pérdida de dependencias** (se
pierden $F \to D$ y $AB \to E$).
