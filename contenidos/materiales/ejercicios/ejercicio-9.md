---
title: Trabajo Práctico de Normalización
---

# Ejercicio 9

Ver los apuntes [](../../apuntes/06-dependencias-funcionales.md) y
[](../../apuntes/07-descomposicion-y-formas-normales.md) para la teoría.

## Consignas

**1.** Siendo $R(A, B, C, D, E, F, G)$ y $F$ el siguiente conjunto de
dependencias funcionales:

$$
\begin{aligned}
AB &\to C & D &\to EG \\
BC &\to D & BE &\to C \\
C &\to A & CG &\to BD \\
ACD &\to B & CE &\to AG
\end{aligned}
$$

Listar las posibles claves candidatas de $R$.

**2.** **a)** Calcular $F^+$ (clausura de $F$) para $R(A_1, A_2, A_3, A_4, A_5,
A_6)$ siendo:

$$
F = \{A_4 \to A_6,\ A_3A_4 \to A_5,\ A_1 \to A_2,\ A_3 \to A_1\}
$$

**b)** Listar las posibles claves candidatas de $R$.

**3.** Una base de datos para una firma inversora consta de los siguientes
atributos: $B$ agente de bolsa; $O$ oficina; $I$ inversor; $S$ acción; $Q$
cantidad de un tipo de acción poseída por un inversor; $D$ dividendo pagado por
un tipo de acción. Con
$F = \{S \to D,\ IS \to Q,\ I \to B,\ B \to O\}$:

**a)** ¿Cuál es la clave de $R(BOISDQ)$? ¿Por qué?

**b)** Plantear otras dependencias derivadas de las expresadas.

**4.** Probar que $\{XY \to Z,\ X \to Y\} \Rightarrow X \to Z$:

**a)** Utilizando los axiomas de Armstrong.

**b)** Utilizando la definición de dependencia funcional.

**5.** Siendo $R(M, N, O, P, Q, R, S)$ y $F$ el siguiente conjunto de
dependencias funcionales:

$$
F = \{MN \to O,\ N \to QR,\ P \to RO,\ O \to S,\ M \to P,\ P \to N\}
$$

Hallar una descomposición en FNBC sin pérdida de información. Justificar cada
paso.

**6.** Dado $R = ABDCEF$ y el conjunto de dependencias funcionales
$\{A \to BC,\ B \to C,\ C \to AC,\ AD \to E,\ AE \to F\}$:

**a)** Determinar todas las claves de $R$. Justificar.

**b)** ¿Está en 2FN? ¿En 3FN? ¿En FNBC?

**c)** Hallar una descomposición en 3FN sin pérdida de información y que
preserve las dependencias funcionales.

**d)** Hallar una descomposición en FNBC sin pérdida de información y que
preserve las dependencias funcionales. ¿Es posible?

**e)** La descomposición de $R$ en $R_1(ABC)$ y $R_2(DEF)$, ¿es sin pérdida de
información? Justificar la respuesta.

**7.** En cada producto de una fábrica intervienen distintas partes en distintas
cantidades. Cada parte se puede comprar a varios proveedores. Se compra al de
mejor precio. En la orden de producción figuran: la fecha de la orden, un número
que la identifica, el producto, las partes que la componen y en qué cantidad, y
el proveedor y el precio de cada parte.

**a)** Diseñar una base de datos relacional en 3FN que permita confeccionar esa
orden y enviar por correo los pedidos a los proveedores para confeccionar cada
orden.

**b)** Explicitar las dependencias funcionales utilizadas.

**c)** Seleccionar claves primarias y justificar.

**8.** Siendo $R$ y $F$ las del ejercicio 3:

**a)** Encontrar una descomposición de $R$ en FNBC sin pérdida de información.
¿Se preservaron las dependencias funcionales?

**b)** Si $R_1(ISQD)$ y $R_2(IBO)$ es una descomposición de $R$: ¿en qué forma
normal se encuentra cada una? ¿Qué anomalías y redundancias subsisten y cuáles
se resolvieron? ¿La descomposición es sin pérdida de información? ¿Se preservan
las dependencias funcionales?

**c)** Ídem b) para $R_1(SD)$, $R_2(IB)$, $R_3(ISQ)$, $R_4(BO)$.

**9.** Sea $R(A, B, C, D, E, F)$ y
$F = \{A \to B,\ CD \to F,\ E \to AD,\ B \to C,\ D \to F\}$:

**a)** ¿La descomposición $R_1(A, B, D)$, $R_2(C, D, E)$, $R_3(B, F)$,
$R_4(A, C)$ es sin pérdida de información?

**b)** ¿Es sin pérdida de dependencias?

**c)** Descomponer $R$ sin pérdida de información ni de dependencias hasta
llevarla a 3FN. Justificar cada paso.

**10.** Dada la relación $R = \{A, B, C, D, E, F\}$ y el conjunto de dependencias
válidas en $R$:

$$
F = \{A \to B,\ A \to C,\ C \to D,\ E \to B,\ D \to F,\ EB \to A\}
$$

indicar cuál de las siguientes afirmaciones es cierta (o sea, la clausura de
esos conjuntos de dependencias contiene a $F$):

- **a)** $\{A \to B, A \to C, C \to D, E \to B, D \to F, EB \to A\}$ es un
  recubrimiento minimal.
- **b)** $\{A \to B, A \to C, C \to D, E \to B, D \to F, B \to A\}$ es un
  recubrimiento minimal.
- **c)** $\{A \to B, A \to C, C \to D, D \to F, E \to A\}$ es un recubrimiento
  minimal.
- **d)** $\{A \to B, C \to D, E \to B, D \to F, EB \to A\}$ es un recubrimiento
  minimal.

**11.** Dada la relación $R = (A, B, C, D)$ y
$F = \{A \to B,\ D \to C,\ B \to D\}$, determinar cuáles de las siguientes
afirmaciones son verdaderas (justificar):

- **a)** $R$ está en 2FN.
- **b)** $R$ está en 3FN.
- **c)** $R_1 = (A, B, D)$ está en FNBC (con las correspondientes dependencias
  funcionales de $R$).
- **d)** Ídem para $R_2 = (A, B, C)$.

**12.** Dada la siguiente relación $R$, responder verdadero o falso:

| I | S | Q |
| - | - | - |
| 1 | 1 | 1 |
| 4 | 2 | 1 |
| 3 | 3 | 3 |
| 2 | 1 | 1 |
| 1 | 4 | 1 |
| 1 | 6 | 5 |

- **a)** $R$ está en 2FN.
- **b)** $R$ está en 3FN.
- **c)** La clave es $IS$.
- **d)** $R$ está en FNBC.
- **e)** $I \leftrightarrow Q$ (es decir, $I \to Q$ y $Q \to I$).

---

## Resoluciones

### Ejercicio 1

El atributo $F$ de $R$ **no aparece en ninguna dependencia**, así que no lo
determina nada y tiene que estar en toda clave. Para no confundirlo con el
conjunto de dependencias, al conjunto se lo llama $\mathcal{F}$ en esta
resolución.

Clausuras de los atributos solos: $A^+ = A$, $B^+ = B$, $C^+ = CA$,
$D^+ = DEG$, $E^+ = E$, $G^+ = G$. Ninguno es superclave.

**Toda clave contiene a $B$ o a $C$.** Todas las dependencias que agregan
atributos fuera de $\{A, D, E, G\}$ tienen $B$ o $C$ en el antecedente (salvo
$D \to EG$, que no sale de ese conjunto). Entonces, si $X \subseteq ADEG$,
$X^+ \subseteq ADEG$ y $X$ no es superclave.

**Pares con $B$:**

- $(AB)^+$: $AB \to C$, $BC \to D$, $D \to EG$: $ABCDEG$. **Superclave.**
- $(BC)^+$: $BC \to D$, $C \to A$, $D \to EG$: $ABCDEG$. **Superclave.**
- $(BD)^+$: $D \to EG$, $BE \to C$, $C \to A$: $ABCDEG$. **Superclave.**
- $(BE)^+$: $BE \to C$, $C \to A$, $BC \to D$, $D \to EG$: $ABCDEG$.
  **Superclave.**
- $(BG)^+ = BG$. No.

**Pares con $C$ (sin $B$):**

- $(AC)^+ = AC$. No.
- $(CD)^+$: $C \to A$, $D \to EG$, $CG \to BD$: $ABCDEG$. **Superclave.**
- $(CE)^+$: $CE \to AG$, $CG \to BD$: $ABCDEG$. **Superclave.**
- $(CG)^+$: $CG \to BD$, $C \to A$, $D \to EG$: $ABCDEG$. **Superclave.**

No hay claves de más atributos: un conjunto con $B$ que no contenga a $AB$,
$BC$, $BD$ ni $BE$ es $B$ o $BG$; uno con $C$ (sin $B$) que no contenga a $CD$,
$CE$ ni $CG$ es $C$ o $AC$, y ninguno de ellos es superclave. Agregando el
atributo $F$, las **claves candidatas** son:

$$
ABF,\ BCF,\ BDF,\ BEF,\ CDF,\ CEF,\ CGF
$$

> Si el esquema fuera $R(A, B, C, D, E, G)$ (como en la versión clásica del
> ejercicio, sin el atributo $F$), las claves son $AB$, $BC$, $BD$, $BE$, $CD$,
> $CE$ y $CG$.

### Ejercicio 2

**a)** $F^+$ es el conjunto de todas las $X \to Y$ con $Y \subseteq X^+$. Para
describirlo alcanza con la clausura de cada atributo:

- $A_1^+ = A_1A_2$
- $A_2^+ = A_2$
- $A_3^+ = A_3A_1A_2$ (por $A_3 \to A_1$ y $A_1 \to A_2$)
- $A_4^+ = A_4A_6$
- $A_5^+ = A_5$, $A_6^+ = A_6$
- $(A_3A_4)^+ = A_1A_2A_3A_4A_5A_6$ (agregando $A_3A_4 \to A_5$)

Para cualquier $X$: $X^+$ agrega $A_2$ si $X$ contiene a $A_1$ o a $A_3$;
$A_1$ si contiene a $A_3$; $A_6$ si contiene a $A_4$; y $A_5$ si contiene a
$A_3$ y $A_4$. Por lo tanto, las dependencias no triviales de $F^+$ (con un
atributo a la derecha y antecedente mínimo) son:

$$
A_1 \to A_2,\quad A_3 \to A_1,\quad A_3 \to A_2,\quad A_4 \to A_6,\quad
A_3A_4 \to A_5
$$

y $F^+$ está formado por estas, más todas las que se obtienen de ellas
**aumentando el antecedente** y uniendo consecuentes (por ejemplo
$A_3A_5 \to A_1A_2$, $A_1A_4 \to A_2A_6$, $A_3A_4 \to A_1A_2A_5A_6$), más las
**triviales** ($Y \subseteq X$).

**b)** $A_3$ y $A_4$ no aparecen en ningún consecuente, así que están en toda
clave, y $(A_3A_4)^+ = R$. La **única clave** es $A_3A_4$.

### Ejercicio 3

**a)** La clave es $IS$. $I$ y $S$ no aparecen en ningún consecuente, así que
tienen que estar en toda clave. Además:

$$
(IS)^+ = IS \xrightarrow{S \to D} ISD \xrightarrow{IS \to Q} ISDQ
\xrightarrow{I \to B} ISDQB \xrightarrow{B \to O} ISDQBO = R
$$

Como $I^+ = IBO$ y $S^+ = SD$, ninguno solo alcanza: $IS$ es la única clave.

**b)** Algunas dependencias derivadas:

- $I \to O$ (transitividad de $I \to B$ y $B \to O$).
- $I \to BO$ (unión de $I \to B$ e $I \to O$).
- $IS \to D$ (aumentatividad de $S \to D$ con $I$, y descomposición).
- $IS \to B$, $IS \to O$ (aumentatividad de $I \to B$ y de $I \to O$ con $S$).
- $IS \to BODQ$ (unión de las anteriores con $IS \to Q$).
- $IB \to O$ y $SB \to O$ (aumentatividad de $B \to O$).
- $ID \to BO$ (aumentatividad de $I \to BO$).

### Ejercicio 4

**a)** Con los axiomas de Armstrong:

1. $X \to Y$ (dato).
2. $X \to XY$ (aumentatividad de 1 con $X$, ya que $XX = X$).
3. $XY \to Z$ (dato).
4. $X \to Z$ (transitividad de 2 y 3).

**b)** Con la definición: sea $r$ una relación que cumple ambas dependencias y
sean $t, t'$ dos tuplas de $r$ con $t[X] = t'[X]$.

1. Por $X \to Y$, $t[Y] = t'[Y]$.
2. Entonces $t[XY] = t'[XY]$ (coinciden en $X$ y en $Y$).
3. Por $XY \to Z$, $t[Z] = t'[Z]$.

Como vale para todo par de tuplas que coinciden en $X$, se cumple $X \to Z$.

### Ejercicio 5

**Clausura de cada atributo**

- $M^+ = MP$ (por $M \to P$); luego $P \to RO$ y $P \to N$: $MPRON$; luego
  $N \to QR$ y $O \to S$: $M^+ = MNOPQRS = R$
- $N^+ = NQR$
- $O^+ = OS$
- $P^+ = PRO$, luego $P \to N$, $N \to QR$ y $O \to S$: $PRONQS$
- $Q^+ = Q$, $R^+ = R$, $S^+ = S$

**Clave candidata.** $M$ no aparece en ningún consecuente, está en toda clave, y
$M^+ = R$: $M$ es superclave de un solo atributo, entonces es la **única
clave**.

**Forma normal.** Los antecedentes $N$, $P$, $O$ no son superclave ($N^+$,
$P^+$ y $O^+$ no contienen a $M$), así que $R$ **no está en FNBC** (ni en 3FN,
porque $Q$, $R$ y $S$ dependen de $N$, $P$ u $O$, que no son superclave).

**Descomposición.** Se separan las DF cuyo antecedente no es la clave y se
parte $R$ por cada una, de a una por vez:

**Paso 1: $O \to S$.**

- $R_1(O, S)$ con $F_1 = \{O \to S\}$; clave $O$: **FNBC**. ✔
- $R_2(M, N, O, P, Q, R)$ con $F_2 = \{MN \to O,\ N \to QR,\ P \to RO,\ M \to P,\ P \to N\}$.
- Sin pérdida: $R_1 \cap R_2 = O$ y $O \to S$ (todo $R_1$). ✔

**Paso 2: $N \to QR$ en $R_2$.**

- $R_{21}(N, Q, R)$ con $N \to QR$; clave $N$: **FNBC**. ✔
- $R_{22}(M, N, O, P)$ con $F_{22} = \{MN \to O,\ P \to O,\ M \to P,\ P \to N\}$
  (se descarta $P \to R$ porque $R$ ya no está). Clave $M$; $P \to NO$ viola la
  FNBC.
- Sin pérdida: $R_{21} \cap R_{22} = N$ y $N \to QR$ (todo $R_{21}$). ✔

**Paso 3: $P \to NO$ en $R_{22}$.**

- $R_{221}(P, N, O)$ con $P \to N$ y $P \to O$; clave $P$ ($N^+ = NQR$ y
  $O^+ = OS$ no contienen a $P$): **FNBC**. ✔
- $R_{222}(M, P)$ con $M \to P$; clave $M$: **FNBC**. ✔
- Sin pérdida: $R_{221} \cap R_{222} = P$ y $P \to NO$ (todo $R_{221}$). ✔

Como cada separación fue sin pérdida de información, el resultado también:

```text
R1(O, S)        F1 = {O → S}
R2(N, Q, R)     F2 = {N → QR}
R3(P, N, O)     F3 = {P → N, P → O}
R4(M, P)        F4 = {M → P}
```

**Dependencias.** Se verifican con clausuras sobre
$F' = \{O \to S,\ N \to QR,\ P \to NO,\ M \to P\}$:

- $P \to R$ (parte de $P \to RO$): $P^+ = PNOQRS$, contiene $R$ y $O$. ✔
- $MN \to O$: $MN^+ = MNPOQRS$ (por $M \to P$ y $P \to NO$). ✔

**No se pierden dependencias.**

### Ejercicio 6

**Clausura de cada atributo**

- $A^+ = ABC$ (por $A \to BC$)
- $B^+ = BC$, luego $C \to AC$ agrega $A$: $B^+ = ABC$
- $C^+ = AC$, luego $A \to BC$ agrega $B$: $C^+ = ABC$
- $D^+ = D$
- $E^+ = E$
- $F^+ = F$

$A$, $B$ y $C$ son **equivalentes** ($A^+ = B^+ = C^+ = ABC$).

**a) Claves.** $D$ no aparece en ningún consecuente: está en toda clave. Se arma
$AD^+$ paso a paso:

- $AD^+ = AD$
- $AD^+ = ABCD$ (por $A \to BC$)
- $AD^+ = ABCDE$ (por $AD \to E$)
- $AD^+ = ABCDEF$ (por $AE \to F$)

$AD$ es superclave y minimal ($A^+ = ABC$ y $D^+ = D$ no alcanzan). Como
$A \leftrightarrow B \leftrightarrow C$, también $BD$ y $CD$ son claves. Las
**claves** son:

$$
AD,\quad BD,\quad CD
$$

Atributos que forman parte de alguna clave: $A, B, C, D$. No clave: $E, F$.

**b) Formas normales.**

- **2FN: sí.** Las partes de las claves son $A$, $B$, $C$ y $D$, cuyas
  clausuras ($ABC$ y $D$) no contienen a ningún atributo no clave ($E$, $F$): no hay
  dependencias parciales.
- **3FN: no.** En $AE \to F$, $AE$ no es superclave ($AE^+ = ABCEF$, no tiene
  $D$) y $F$ depende de $AE$, que no es superclave, o sea que es transitiva ($AD \to AE \to F$).
- **FNBC: no**, por lo anterior (y además $A \to BC$ y $B \to C$ tienen
  antecedentes que no son superclave de $R$).

**c) 3FN sin pérdida de información ni de dependencias** (síntesis).

*Recubrimiento minimal.*

1. Consecuentes simples: $A \to B$, $A \to C$, $B \to C$, $C \to A$ (de
   $C \to AC$ se descarta $C \to C$ por trivial), $AD \to E$, $AE \to F$.
2. Atributos extraños: en $AD \to E$, $A^+ = ABC$ y $D^+ = D$ no contienen a
   $E$; en $AE \to F$, $A^+ = ABC$ y $E^+ = E$ no contienen a $F$. No hay.
3. Dependencias redundantes: $A \to C$ se deduce de $A \to B$ y $B \to C$, se
   elimina. Las demás no.

$$
F_m = \{A \to B,\ B \to C,\ C \to A,\ AD \to E,\ AE \to F\}
$$

*Relaciones.* Se agrupan las DF con antecedentes equivalentes
($A \equiv B \equiv C$) y se crea una relación por grupo:

```text
R1(A, B, C)     F1 = {A → B, B → C, C → A}
R2(A, D, E)     F2 = {AD → E}
R3(A, E, F)     F3 = {AE → F}
```

La clave $AD$ está contenida en $R_2$, así que no hace falta agregar otra
tabla. Cada DF de $F_m$ quedó en una tabla: **sin pérdida de dependencias**. ✔

*Sin pérdida de información* (_tableau_):

|       | A     | B        | C        | D        | E        | F        |
| ----- | ----- | -------- | -------- | -------- | -------- | -------- |
| $ABC$ | $a_1$ | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $ADE$ | $a_1$ | $b_{22}$ | $b_{23}$ | $a_4$    | $a_5$    | $b_{26}$ |
| $AEF$ | $a_1$ | $b_{32}$ | $b_{33}$ | $b_{34}$ | $a_5$    | $a_6$    |

**$A \to B$ y $B \to C$.** Las tres filas tienen $a_1$ en $A$: todas toman
$a_2$ en $B$ y luego $a_3$ en $C$:

|       | A     | B     | C     | D        | E        | F        |
| ----- | ----- | ----- | ----- | -------- | -------- | -------- |
| $ABC$ | $a_1$ | $a_2$ | $a_3$ | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $ADE$ | $a_1$ | $a_2$ | $a_3$ | $a_4$    | $a_5$    | $b_{26}$ |
| $AEF$ | $a_1$ | $a_2$ | $a_3$ | $b_{34}$ | $a_5$    | $a_6$    |

**$AE \to F$.** Las filas 2 y 3 coinciden en $A$ y $E$, entonces la fila 2 toma
$a_6$ en $F$:

|       | A     | B     | C     | D        | E        | F        |
| ----- | ----- | ----- | ----- | -------- | -------- | -------- |
| $ABC$ | $a_1$ | $a_2$ | $a_3$ | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $ADE$ | $a_1$ | $a_2$ | $a_3$ | $a_4$    | $a_5$    | $a_6$    |
| $AEF$ | $a_1$ | $a_2$ | $a_3$ | $b_{34}$ | $a_5$    | $a_6$    |

La fila $ADE$ quedó con todas "$a$": **sin pérdida de información**. ✔

**d) FNBC sin pérdida de información ni de dependencias: sí es posible**, y la
descomposición de c) ya lo cumple:

- $R_1(A, B, C)$: claves $A$, $B$ y $C$; todos los antecedentes son clave.
- $R_2(A, D, E)$: la única DF no trivial es $AD \to E$ y $AD$ es clave de
  $R_2$ ($A^+ = A$ y $D^+ = D$, $AE^+ = AE$).
- $R_3(A, E, F)$: la única DF no trivial es $AE \to F$ y $AE$ es clave de
  $R_3$.

Las tres están en FNBC.

**e) $R_1(ABC)$ y $R_2(DEF)$, ¿sin pérdida de información?**

**No.** La intersección es vacía: $R_1 \cap R_2 = \emptyset$, y para que
valga el teorema de la sección 2.1 la intersección tendría que determinar a
$R_1$ o a $R_2$. En el _tableau_ las dos filas no coinciden en ninguna columna
(la fila $ABC$ tiene $a$ solo en $A, B, C$ y la fila $DEF$ solo en $D, E, F$),
no se puede aplicar ninguna DF y no aparece una fila con todas "$a$". Por
ejemplo, con $r = \{(1,1,1,1,1,1),\ (2,2,2,2,2,2)\}$ (que cumple $F$) el
_join_ de las proyecciones da cuatro tuplas, entre ellas la falsa
$(1,1,1,2,2,2)$.

### Ejercicio 7

Es el ejemplo integrador de la sección 2.5 del apunte
[](../../apuntes/06-dependencias-funcionales.md).

**b) Dependencias funcionales:**

- `producto, parte` $\to$ `cantidad` (cuánto de cada parte lleva un producto).
- `parte, proveedor` $\to$ `precio` (cada proveedor cotiza cada parte).
- `proveedor` $\to$ `direccion` (para enviar el pedido por correo).
- `numero` $\to$ `fecha, producto` (cada orden es de un producto, en una
  fecha).

El proveedor de cada parte no se guarda en la orden: es el de **menor precio**
en `LISTA`, así que se deduce.

**a) Tablas en 3FN:**

```text
COMP(producto, parte, cantidad)
LISTA(parte, proveedor, precio)
PROVEEDOR(proveedor, direccion)
ORDEN(numero, fecha, producto)
```

Cada tabla tiene una sola DF no trivial y su antecedente es la clave, así que
están en 3FN (de hecho en FNBC). Para confeccionar la orden se busca en `COMP`
la composición del producto; para cada parte se elige en `LISTA` el proveedor
de menor precio, y en `PROVEEDOR` su dirección para enviarle el pedido.

**c) Claves primarias:**

- `COMP(producto, parte)`: un producto tiene muchas partes y una parte está en
  muchos productos; la cantidad depende de los dos.
- `LISTA(parte, proveedor)`: una parte la venden varios proveedores y un
  proveedor vende varias partes; el precio depende de los dos.
- `PROVEEDOR(proveedor)` y `ORDEN(numero)`: determinan al resto de los
  atributos de su tabla.

Además, `ORDEN(producto)` referencia a `COMP(producto)` y
`LISTA(proveedor)` referencia a `PROVEEDOR(proveedor)` (claves foráneas).

### Ejercicio 8

$R(B, O, I, S, D, Q)$, $F = \{S \to D,\ IS \to Q,\ I \to B,\ B \to O\}$ y
clave $IS$ (ver el ejercicio 3).

**a)** Se parte por las DF cuyo antecedente no es superclave:

1. **$S \to D$.** $(S, D)$ y $(B, O, I, S, Q)$; intersección $S \to SD$.
2. **$I \to BO$** en $(B, O, I, S, Q)$. $(I, B, O)$ e $(I, S, Q)$; intersección
   $I \to IBO$.
3. **$B \to O$** en $(I, B, O)$ (dependencia transitiva, $B$ no es
   superclave). $(B, O)$ e $(I, B)$; intersección $B \to BO$.

```text
R1(S, D)        F1 = {S → D}
R2(I, S, Q)     F2 = {IS → Q}
R3(I, B)        F3 = {I → B}
R4(B, O)        F4 = {B → O}
```

Cada partición en dos es sin pérdida de información, así que el resultado
también lo es. Todas las tablas están en FNBC y cada DF de $F$ quedó en una de
ellas: **se preservan las dependencias**.

**b)** $R_1(I, S, Q, D)$ y $R_2(I, B, O)$:

- $R_1$: $F_1 = \{S \to D,\ IS \to Q\}$, clave $IS$. $S \to D$ es parcial:
  **1FN**.
- $R_2$: $F_2 = \{I \to B,\ B \to O\}$, clave $I$. No hay parciales (clave de
  un atributo) pero $B \to O$ es transitiva: **2FN**.
- **Sin pérdida de información:** $R_1 \cap R_2 = I$ y $I \to IBO = R_2$.
- **Se preservan las dependencias:** las cuatro DF quedaron en alguna tabla.

Qué se resolvió:

- El agente $B$ y la oficina $O$ ya no se repiten por cada acción que tiene un
  inversor: se guardan una vez por inversor.
- Se puede dar de alta un inversor (con su agente) aunque todavía no tenga
  acciones.

Qué subsiste:

- **En $R_1$:** el dividendo $D$ se repite en cada fila de un inversor que
  tiene la acción $S$. Si cambia el dividendo hay que actualizar muchas filas
  (anomalía de actualización); no se puede registrar el dividendo de una acción
  que nadie tiene (inserción); si se vende la última tenencia de una acción se
  pierde su dividendo (borrado).
- **En $R_2$:** la oficina $O$ se repite para cada inversor de un mismo agente.
  Si el agente se muda hay que cambiar varias filas; no se puede registrar la
  oficina de un agente sin inversores; y al borrar el último inversor de un
  agente se pierde su oficina.

**c)** $R_1(S, D)$, $R_2(I, B)$, $R_3(I, S, Q)$, $R_4(B, O)$: es la
descomposición de a).

- Las cuatro tablas están en **FNBC** (en cada una el único antecedente es la
  clave).
- No subsisten anomalías ni redundancias por dependencias funcionales: cada
  hecho (dividendo de una acción, agente de un inversor, oficina de un agente,
  cantidad de una tenencia) se guarda una sola vez.
- **Sin pérdida de información.** _Tableau_ (columnas $B, O, I, S, D, Q$):

  |       | B        | O        | I        | S        | D        | Q        |
  | ----- | -------- | -------- | -------- | -------- | -------- | -------- |
  | $SD$  | $b_{11}$ | $b_{12}$ | $b_{13}$ | $a_4$    | $a_5$    | $b_{16}$ |
  | $IB$  | $a_1$    | $b_{22}$ | $a_3$    | $b_{24}$ | $b_{25}$ | $b_{26}$ |
  | $ISQ$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $b_{35}$ | $a_6$    |
  | $BO$  | $a_1$    | $a_2$    | $b_{43}$ | $b_{44}$ | $b_{45}$ | $b_{46}$ |

  Por $S \to D$ (filas 1 y 3) $b_{35} = a_5$; por $I \to B$ (filas 2 y 3)
  $b_{31} = a_1$; por $B \to O$ (filas 2, 3 y 4) $b_{22} = b_{32} = a_2$. La
  fila $ISQ$ queda con todas "$a$".
- **Se preservan las dependencias:** cada DF de $F$ está en una tabla.

### Ejercicio 9

**Clausura de cada atributo**

- $A^+ = AB$ (por $A \to B$), luego $B \to C$ agrega $C$: $A^+ = ABC$
- $B^+ = BC$
- $C^+ = C$
- $D^+ = DF$ (por $D \to F$)
- $E^+ = EAD$ (por $E \to AD$), luego $A \to B$, $B \to C$, $D \to F$:
  $E^+ = ABCDEF = R$
- $F^+ = F$

**Clave.** $E$ no aparece en ningún consecuente y $E^+ = R$: la **única clave**
es $E$.

**a) ¿Sin pérdida de información?** _Tableau_ (columnas $A \dots F$):

|       | A        | B        | C        | D        | E        | F        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $ABD$ | $a_1$    | $a_2$    | $b_{13}$ | $a_4$    | $b_{15}$ | $b_{16}$ |
| $CDE$ | $b_{21}$ | $b_{22}$ | $a_3$    | $a_4$    | $a_5$    | $b_{26}$ |
| $BF$  | $b_{31}$ | $a_2$    | $b_{33}$ | $b_{34}$ | $b_{35}$ | $a_6$    |
| $AC$  | $a_1$    | $b_{42}$ | $a_3$    | $b_{44}$ | $b_{45}$ | $b_{46}$ |

**$A \to B$.** Las filas 1 y 4 tienen $a_1$ en $A$, entonces la fila 4 toma
$a_2$ en $B$:

|       | A        | B        | C        | D        | E        | F        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $ABD$ | $a_1$    | $a_2$    | $b_{13}$ | $a_4$    | $b_{15}$ | $b_{16}$ |
| $CDE$ | $b_{21}$ | $b_{22}$ | $a_3$    | $a_4$    | $a_5$    | $b_{26}$ |
| $BF$  | $b_{31}$ | $a_2$    | $b_{33}$ | $b_{34}$ | $b_{35}$ | $a_6$    |
| $AC$  | $a_1$    | $a_2$    | $a_3$    | $b_{44}$ | $b_{45}$ | $b_{46}$ |

**$B \to C$.** Las filas 1, 3 y 4 tienen $a_2$ en $B$, entonces las filas 1 y 3
toman $a_3$ en $C$:

|       | A        | B        | C     | D        | E        | F        |
| ----- | -------- | -------- | ----- | -------- | -------- | -------- |
| $ABD$ | $a_1$    | $a_2$    | $a_3$ | $a_4$    | $b_{15}$ | $b_{16}$ |
| $CDE$ | $b_{21}$ | $b_{22}$ | $a_3$ | $a_4$    | $a_5$    | $b_{26}$ |
| $BF$  | $b_{31}$ | $a_2$    | $a_3$ | $b_{34}$ | $b_{35}$ | $a_6$    |
| $AC$  | $a_1$    | $a_2$    | $a_3$ | $b_{44}$ | $b_{45}$ | $b_{46}$ |

**$D \to F$.** Las filas 1 y 2 tienen $a_4$ en $D$, pero en $F$ las dos tienen
"$b$": se igualan ($b_{26}$ pasa a ser $b_{16}$), sin que aparezca ninguna "$a$".

**$E \to AD$.** Solo la fila 2 tiene $a_5$ en $E$: no se aplica. No hay más
cambios.

**Conclusión:** no queda ninguna fila con todas "$a$": la descomposición
**tiene pérdida de información**.

**b) ¿Sin pérdida de dependencias?** Las DF que quedan en cada tabla (además de
las triviales) son:

- $R_1(A, B, D)$: $\{A \to B\}$
- $R_2(C, D, E)$: $\{E \to C,\ E \to D\}$
- $R_3(B, F)$: ninguna ($B^+ = BC$)
- $R_4(A, C)$: $\{A \to C\}$

Unión: $F' = \{A \to B,\ A \to C,\ E \to CD\}$. Se verifica cada DF de $F$ con
clausuras **sobre $F'$**:

- $A \to B$: está en $F'$. ✔
- $B \to C$: $B^+ = B$, **no contiene a $C$**. ✘
- $E \to AD$: $E^+ = ECD$, **no contiene a $A$**. ✘
- $D \to F$ (y $CD \to F$): $D^+ = D$, **no contiene a $F$**. ✘

**Conclusión:** la descomposición **tiene pérdida de dependencias**.

**c) 3FN sin pérdida de información ni de dependencias** (síntesis).

*Recubrimiento minimal.*

1. Consecuentes simples: $E \to AD$ se separa en $E \to A$ y $E \to D$.
2. Atributos extraños: en $CD \to F$, $C$ es extraño porque $D^+ = DF$ ya
   contiene a $F$: queda $D \to F$, que ya está.
3. Dependencias redundantes: ninguna. Sin $A \to B$, $A^+ = A$; sin
   $B \to C$, $B^+ = B$; sin $D \to F$, $D^+ = D$; sin $E \to A$,
   $E^+ = EDF$; sin $E \to D$, $E^+ = EABC$.

$$
F_m = \{A \to B,\ B \to C,\ D \to F,\ E \to A,\ E \to D\}
$$

*Relaciones.* Se agrupa por antecedente y se crea una por grupo:

```text
R1(A, B)       F1 = {A → B}
R2(B, C)       F2 = {B → C}
R3(D, F)       F3 = {D → F}
R4(E, A, D)    F4 = {E → A, E → D}
```

La clave $E$ está contenida en $R_4$, así que no hace falta otra tabla. Cada DF
de $F_m$ quedó en una tabla: **sin pérdida de dependencias**. ✔

*Sin pérdida de información* (_tableau_, columnas $A \dots F$):

|       | A        | B        | C        | D        | E        | F        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $AB$  | $a_1$    | $a_2$    | $b_{13}$ | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $BC$  | $b_{21}$ | $a_2$    | $a_3$    | $b_{24}$ | $b_{25}$ | $b_{26}$ |
| $DF$  | $b_{31}$ | $b_{32}$ | $b_{33}$ | $a_4$    | $b_{35}$ | $a_6$    |
| $EAD$ | $a_1$    | $b_{42}$ | $b_{43}$ | $a_4$    | $a_5$    | $b_{46}$ |

**$A \to B$.** Las filas 1 y 4 tienen $a_1$ en $A$: la fila 4 toma $a_2$ en
$B$.

**$B \to C$.** Las filas 1, 2 y 4 tienen $a_2$ en $B$: las filas 1 y 4 toman
$a_3$ en $C$.

**$D \to F$.** Las filas 3 y 4 tienen $a_4$ en $D$: la fila 4 toma $a_6$ en
$F$.

|       | A        | B        | C        | D        | E        | F        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $AB$  | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $BC$  | $b_{21}$ | $a_2$    | $a_3$    | $b_{24}$ | $b_{25}$ | $b_{26}$ |
| $DF$  | $b_{31}$ | $b_{32}$ | $b_{33}$ | $a_4$    | $b_{35}$ | $a_6$    |
| $EAD$ | $a_1$    | $a_2$    | $a_3$    | $a_4$    | $a_5$    | $a_6$    |

La fila $EAD$ quedó con todas "$a$": **sin pérdida de información**. ✔

Las cuatro tablas están en 3FN (y también en FNBC, porque cada antecedente es
la clave de su tabla).

### Ejercicio 10

Hay que ver, para cada opción, si el conjunto es **equivalente** a $F$ (cada
uno cubre al otro) y si es **minimal**. En $F$: $A^+ = ABCDF$, $E^+ = EBACDF$
(por $E \to B$ y $EB \to A$).

- **a) Falsa.** Es el mismo $F$, así que es equivalente, pero **no es
  minimal**: en $EB \to A$ el atributo $B$ es extraño ($E^+$ ya contiene a
  $A$), y una vez reemplazada por $E \to A$, la DF $E \to B$ es redundante
  ($E \to A \to B$).
- **b) Falsa.** $B \to A$ no está en $F^+$ ($B^+ = B$ respecto de $F$): no es
  equivalente.
- **c) Verdadera.** Con $G = \{A \to B, A \to C, C \to D, D \to F, E \to A\}$:
  - $G$ cubre a $F$: $E \to B$ sale de $E \to A \to B$, y $EB \to A$ de
    $E \to A$. Las demás están en $G$.
  - $F$ cubre a $G$: la única que no está en $F$ es $E \to A$, y $E^+$ respecto
    de $F$ contiene a $A$.
  - Es minimal: consecuentes simples, antecedentes de un solo atributo, y
    ninguna DF se deduce de las otras (si se saca $A \to B$, $A^+ = ACDF$; si se
    saca $A \to C$, $A^+ = AB$; si se saca $C \to D$, $C^+ = C$; si se saca
    $D \to F$, $D^+ = D$; si se saca $E \to A$, $E^+ = E$).
- **d) Falsa.** Falta $A \to C$: con ese conjunto, $A^+ = AB$, así que no cubre
  a $F$.

### Ejercicio 11

$A$ no aparece en ningún consecuente y $A^+ = ABDC$: la **única clave** es
$A$.

- **a) Verdadera.** La clave tiene un solo atributo, así que no puede haber
  dependencias parciales: está en 2FN.
- **b) Falsa.** $B \to D$ (y $D \to C$) son transitivas: $B$ no es superclave
  ($B^+ = BDC$ no contiene a $A$).
- **c) Falsa.** En $R_1(A, B, D)$ valen $A \to B$ y $B \to D$; la clave es $A$ y
  $B \to D$ tiene un antecedente que no es superclave.
- **d) Falsa.** En $R_2(A, B, C)$ valen $A \to B$ y $B \to C$ (esta última es
  de $F^+$: $B \to D \to C$). La clave es $A$ y $B \to C$ viola la FNBC.

### Ejercicio 12

Una instancia **no alcanza para afirmar** una DF, solo para descartarla (ver la
sección 2.1 del apunte); así que se toman como DF las que la tabla no refuta.

- $I \to Q$ es falsa: $I = 1$ aparece con $Q = 1$ y $Q = 5$.
- $Q \to I$ es falsa: $Q = 1$ aparece con $I = 1$, $4$ y $2$.
- $I \to S$, $S \to I$ y $Q \to S$ son falsas: $I = 1$ aparece con $S = 1$, $4$
  y $6$; $S = 1$ con $I = 1$ y $2$; $Q = 1$ con $S = 1$, $2$ y $4$.
- $S \to Q$ **se cumple** en la instancia ($S = 1$ siempre tiene $Q = 1$; los
  demás valores de $S$ aparecen una vez).
- Los pares $IS$ no se repiten; $IQ$ ($1,1$ dos veces) y $SQ$ ($1,1$ dos veces)
  sí.

Respuestas:

- **a) Falsa.** Si se acepta $S \to Q$, $Q$ (no clave) depende de una parte de
  la clave $IS$: dependencia parcial.
- **b) Falsa**, porque no está en 2FN.
- **c) Verdadera.** $IS$ no se repite en ninguna fila, mientras que $I$, $S$,
  $Q$, $IQ$ y $SQ$ sí: es la única clave compatible con la instancia.
- **d) Falsa**, porque ni siquiera está en 2FN (además $S$ no es superclave).
- **e) Falsa.** No vale ni $I \to Q$ ni $Q \to I$.

---

## Preguntas de repaso de la unidad

Ver la sección "Preguntas de repaso" del apunte
[](../../apuntes/07-descomposicion-y-formas-normales.md).

---

## Ejercicios resueltos

### Ejemplo 1: normalización por dependencias parciales

Ver la sección "Ejemplo paso a paso" del apunte
[](../../apuntes/07-descomposicion-y-formas-normales.md) (con
$R = (A, B, C, D, E, F)$ y $F = \{AB \to C;\ AD \to F;\ AC \to E\}$) y el
algoritmo alternativo de síntesis a partir del recubrimiento minimal.

### Ejemplo 2: equivalencia de conjuntos de dependencias

Dados $DF_1 = \{A \to B, B \to A, A \to C, A \to D\}$ y
$DF_2 = \{A \to B, B \to A, B \to C, B \to D\}$, ver la sección "Equivalencia
de conjuntos de dependencias" del apunte
[](../../apuntes/06-dependencias-funcionales.md): resultan equivalentes.

### Ejemplo 3: recubrimiento minimal

Dado $E = \{B \to A, D \to A, AB \to D\}$, el recubrimiento minimal es
$\{D \to A, B \to D\}$ (ver la sección "Recubrimiento minimal" del apunte
[](../../apuntes/06-dependencias-funcionales.md)).
