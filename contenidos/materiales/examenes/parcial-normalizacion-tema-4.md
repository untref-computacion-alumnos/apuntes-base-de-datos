---
title: Parcial de Normalización — Tema 4
---

# Parcial de Normalización: Tema 4

Consignas del Tema 4 del parcial de normalización (2025). Ver los apuntes
[](../../apuntes/07-dependencias-funcionales.md) y
[](../../apuntes/08-descomposicion-y-formas-normales.md) para la teoría.

> Nota: en el original aparecía `O->NO` (dependencia trivial en parte); por
> analogía con el Tema 2 se corrigió a $O \to N$.

## Consignas

**1.** Dado $R(N, P, K, L, M, O)$ y el conjunto de dependencias funcionales

$$
F = \{N \to PO,\ O \to N,\ KM \to L,\ M \to K,\ NK \to M\}
$$

- **a)** ¿Está $R$ en tercera forma normal?
- **b)** ¿Es $F$ minimal?
- **c)** Llevar a la 3FNBC sin pérdida de información.
- **d)** Verificar si en la descomposición resultante se pierden dependencias.
- **e)** Decidir si la descomposición $R_1(N, P, K)$, $R_2(K, M)$ y
  $R_3(L, O, M)$ es sin pérdida de información.

Justificar cada paso.

---

## Resolución

Se sigue el orden de [](../ejercicios/metodo-normalizacion.md): clausuras →
claves → forma normal (a) → ¿es minimal? (b) → recubrimiento minimal y
descomposición (c) → verificaciones (d y e).

> "3FNBC" se interpreta como FNBC (forma normal de Boyce-Codd). Las letras
> escritas juntas indican un conjunto de atributos: $NK = \{N, K\}$.

**Clausura de cada atributo**

- $N^+ = NPO$ (por $N \to PO$)
- $P^+ = P$
- $O^+ = ONP$ (por $O \to N$, y después $N \to PO$)
- $K^+ = K$
- $L^+ = L$
- $M^+ = MKL$ (por $M \to K$, y después $KM \to L$, ya que $K$ entró)

$N$ y $O$ son **equivalentes**: $N \to O$ (sale de $N \to PO$) y $O \to N$.
Donde aparezca $N$ en una clave se puede poner $O$, y viceversa.

**Claves candidatas.** Todos los atributos aparecen en algún consecuente, así
que no hay ninguno que esté obligatoriamente en toda clave. Se razona así:

- $P$ y $L$ solo aparecen a la derecha de las DF (nunca determinan nada), así
  que no forman parte de ninguna clave.
- $N$ solo se obtiene a partir de $O$, y $O$ solo a partir de $N$. Entonces
  toda clave tiene que contener a $N$ o a $O$.
- $N^+ = NPO$ no alcanza (faltan $K$, $L$ y $M$). Se le agrega otro atributo.

Se arma $(NK)^+$ paso a paso:

- $(NK)^+ = NK$
- $(NK)^+ = NKPOM$ (por $N \to PO$ y $NK \to M$)
- $(NK)^+ = NKPOML$ (por $KM \to L$, ya que $M$ entró en el paso anterior)

Se arma $(NM)^+$ paso a paso:

- $(NM)^+ = NM$
- $(NM)^+ = NMPOK$ (por $N \to PO$ y $M \to K$)
- $(NM)^+ = NMPOKL$ (por $KM \to L$, ya que $K$ entró en el paso anterior)

Las dos clausuras dan todo $R$: $NK$ y $NM$ son superclaves. Son **minimales**
porque ninguna de sus partes alcanza sola: $N^+ = NPO$, $K^+ = K$ y
$M^+ = MKL$. Agregar $P$ o $L$ a $N$ no sirve ($NP^+ = NPO$, $NL^+ = NPOL$), y
$NO^+ = NPO$ tampoco.

Reemplazando $N$ por $O$ se obtienen las otras dos (por ejemplo,
$(OK)^+$ contiene a $N$ por $O \to N$, y desde ahí se llega a todo igual que
con $NK$). Las **claves candidatas** son:

$$
NK,\quad NM,\quad OK,\quad OM
$$

Atributos que forman parte de alguna clave: $N, O, K, M$. Atributos **no
clave**: $P$ y $L$.

### a) ¿Está $R$ en tercera forma normal?

**No.** Se recorre el orden del método:

- **2FN.** $N \to P$ (sale de $N \to PO$): $P$ es no clave y depende solo de
  $N$, que es una parte de la clave $NK$. Es una **dependencia parcial**, así
  que $R$ no está en 2FN.

Como no está en 2FN, tampoco está en 3FN: $R$ se encuentra en **1FN**.

También se ve directo con la definición de 3FN: en $N \to P$, $N$ no es
superclave ($N^+ = NPO$) y $P$ no forma parte de ninguna clave, así que no se
cumple ninguna de las dos condiciones.

### b) ¿Es $F$ minimal?

**No**, por dos motivos (alcanza con uno):

1. $N \to PO$ tiene dos atributos en el consecuente.
2. En $KM \to L$ el atributo $K$ es **extraño**: $M^+ = MKL$ ya contiene a $L$,
   así que $M$ solo alcanza para determinar $L$.

### c) Llevar a la FNBC sin pérdida de información

**Recubrimiento minimal.** Se parte de $F$ y se aplican los tres pasos del
método.

1. **Consecuentes simples.** $N \to PO$ se separa en $N \to P$ y $N \to O$:

   $$
   \{N \to P,\ N \to O,\ O \to N,\ KM \to L,\ M \to K,\ NK \to M\}
   $$

2. **Atributos extraños.** Solo hay que mirar las DF con antecedente de dos
   atributos:
   - $KM \to L$: $M^+ = MKL$ contiene a $L$, así que $K$ es extraño. Queda
     $M \to L$.
   - $NK \to M$: $N^+ = NPO$ y $K^+ = K$ no contienen a $M$. No hay extraños.

3. **DF redundantes.** Se saca cada DF y se calcula la clausura de su
   antecedente con las restantes. Si sigue llegando al consecuente, la DF
   sobra:
   - Sin $N \to P$: $N^+ = NO$. No llega a $P$, es necesaria.
   - Sin $N \to O$: $N^+ = NP$. No llega a $O$, es necesaria.
   - Sin $O \to N$: $O^+ = O$. No llega a $N$, es necesaria.
   - Sin $M \to K$: $M^+ = ML$. No llega a $K$, es necesaria.
   - Sin $M \to L$: $M^+ = MK$. No llega a $L$, es necesaria.
   - Sin $NK \to M$: $(NK)^+ = NKPO$. No llega a $M$, es necesaria.

Ninguna sobra, por lo tanto:

$$
F_m = \{N \to P,\ N \to O,\ O \to N,\ M \to K,\ M \to L,\ NK \to M\}
$$

**Un esquema por cada antecedente.** Se usa el algoritmo de **síntesis**
(sección 5.3 del apunte): se agrupan las DF de $F_m$ que tienen el mismo
antecedente y se crea una tabla con cada grupo. Así se llega a 3FN sin perder
información ni dependencias, y después se mira si cada tabla está en FNBC.

| Antecedente | DF de $F_m$ | Esquema |
| --- | --- | --- |
| $N$ | $N \to P$, $N \to O$ | $(N, P, O)$ |
| $O$ | $O \to N$ | $(O, N)$ |
| $M$ | $M \to K$, $M \to L$ | $(M, K, L)$ |
| $NK$ | $NK \to M$ | $(N, K, M)$ |

Como $(O, N) \subseteq (N, P, O)$, se la elimina por redundante.

**Clave.** $(N, K, M)$ contiene a la clave $NK$ de $R$, así que no hace falta
agregar otra tabla:

```text
R1(N, P, O)    F1 = {N → P, N → O, O → N}    claves N, O
R2(M, K, L)    F2 = {M → K, M → L}           clave M
R3(N, K, M)    F3 = {NK → M, M → K}          claves NK, NM
```

**Sin pérdida de información.** El algoritmo lo garantiza porque $R_3$
contiene una clave de $R$, y se verifica juntando de a dos:

- $R_1 \cap R_3 = N$, y $N$ determina todo $R_1$ ($N \to P$, $N \to O$). ✔ La junta
  $R_1 \bowtie R_3$ tiene los atributos de las dos: $R_1 \cup R_3 = (N, P, O, K, M)$.
- $(N, P, O, K, M) \cap (M, K, L) = \{K, M\}$: los únicos atributos que están
  en las dos son $K$ y $M$. Lo común determina todo $R_2$: con $M$ se obtienen
  $K$ y $L$ ($M \to K$, $M \to L$), así que se llega a $M, K, L$. ✔

**Forma normal de cada tabla.**

- $R_1(N, P, O)$: los antecedentes de sus DF son $N$ y $O$, que son clave de
  $R_1$. **FNBC**. ✔
- $R_2(M, K, L)$: el antecedente $M$ es clave de $R_2$. **FNBC**. ✔
- $R_3(N, K, M)$:
  - $NK \to M$: el antecedente es $NK$, que es clave. Cumple.
  - $M \to K$: dentro de $R_3$, $M^+ = MK$ no contiene a $N$. $M$ no es
    superclave de $R_3$. No cumple.
  - Entonces $R_3$ **no** está en FNBC. ✘ Sí está en 3FN, porque $K$ forma
    parte de una clave ($NK$).

**Llevar $R_3$ a FNBC.** El problema de $R_3(N, K, M)$ es $M \to K$: $M$
determina a $K$ pero no es clave de la tabla. La idea es **sacar esa DF a una
tabla propia** y dejar en $R_3$ solo lo que $M$ no determina. Con $X = M$:

1. **Qué determina $M$ dentro de $R_3$:** $M^+ = MK$ (por $M \to K$; a $N$ no
   llega).
2. **Tabla con la DF problemática:** $X^+ = (M, K)$. Ahí $M$ es clave, así que
   está en FNBC.
3. **Tabla con el resto:** se le quita a $R_3$ lo que $M$ determina, menos el
   propio $M$: $R_3 - (X^+ - X) = (N, K, M) - \{K\} = (N, M)$. Se deja $M$
   para que las dos tablas sigan conectadas.
4. **Sin pérdida de información:** $(M, K) \cap (N, M) = \{M\}$, y $M \to K$
   determina toda $(M, K)$. ✔

Las dos tablas nuevas:

- $(M, K)$: sus atributos ya están todos en $R_2(M, K, L)$, que ya tiene
  $M \to K$. Sería una tabla repetida, así que **se elimina**.
- $(N, M)$: queda como nueva $R_3$. No tiene DF no triviales:
  $N^+ = NPO$ no contiene a $M$, y $M^+ = MKL$ no contiene a $N$. Su única clave es $NM$.
  **FNBC**. ✔

Al quitar $K$ de $R_3$, la DF $NK \to M$ ya no entra en ninguna tabla: es la
dependencia que se pierde (ver d).

**Resultado.** Cada paso fue sin pérdida de información, así que la
descomposición completa también lo es. Además, la clave $NM$ de $R$ quedó
entera en $R_3$.

```text
R1(N, P, O)    F1 = {N → P, N → O, O → N}    claves N, O
R2(M, K, L)    F2 = {M → K, M → L}           clave M
R3(N, M)       F3 = {triviales}              clave NM
```

> En $R_3$ se puede usar $O$ en lugar de $N$, porque son equivalentes.

### d) ¿Se pierden dependencias?

**Después de la síntesis (3FN):** cada DF de $F_m$ quedó dentro de una tabla
($N \to P$, $N \to O$, $O \to N$ en $R_1$; $M \to K$, $M \to L$ en $R_2$;
$NK \to M$ en $R_3$). **No se pierde ninguna.** ✔

**Después de partir $R_3$ (FNBC):** las DF que quedan en cada tabla son:

- $R_1(N, P, O)$: $L_1 = \{N \to P,\ N \to O,\ O \to N\}$
- $R_2(M, K, L)$: $L_2 = \{M \to K,\ M \to L\}$
- $R_3(N, M)$: $L_3 = \emptyset$ (solo triviales)

Unión: $L' = L_1 \cup L_2 \cup L_3 = \{N \to P,\ N \to O,\ O \to N,\ M \to K,\ M \to L\}$.

Para cada DF de $F$ se calcula la clausura de su antecedente **usando solo
$L'$** y se mira si contiene al consecuente:

- $N \to PO$: $N^+ = NPO$, contiene a $P$ y a $O$. ✔
- $O \to N$: está en $L'$. ✔
- $KM \to L$: $(KM)^+ = KML$ (por $M \to L$), contiene a $L$. ✔
- $M \to K$: está en $L'$. ✔
- $NK \to M$: $(NK)^+ = NKPO$ (por $N \to P$ y $N \to O$), **no contiene a
  $M$**. ✘

**Conclusión:** la descomposición en FNBC **pierde la dependencia
$NK \to M$**. Se ve también porque ninguna tabla tiene a $N$ (u $O$), $K$ y $M$
juntos.

La pérdida es **inevitable** si se quiere FNBC. Para conservar $NK \to M$ hace
falta una tabla con $N$, $K$ y $M$, que es justamente la $R_3$ de la síntesis.
En esa tabla vale $M \to K$, y $M$ no es superclave porque no determina a $N$
ni a $O$, así que la tabla no está en FNBC. Sí está en 3FN, porque $K$ forma
parte de una clave (es el mismo caso que $R_4$ en la sección 4.4 del apunte).
Por eso la síntesis deja todo en 3FN sin perder nada, y la FNBC cuesta una
dependencia.

### e) $R_1(N, P, K)$, $R_2(K, M)$, $R_3(L, O, M)$

¿Es sin pérdida de información? Son tres tablas, así que se usa el _tableau_.
Las columnas van en el orden de $R(N, P, K, L, M, O)$. Se escribe "$a_j$"
cuando la columna $j$ está en la tabla y "$b_{ij}$" cuando no:

|       | N        | P        | K        | L        | M        | O        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $NPK$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $KM$  | $b_{21}$ | $b_{22}$ | $a_3$    | $b_{24}$ | $a_5$    | $b_{26}$ |
| $LOM$ | $b_{31}$ | $b_{32}$ | $b_{33}$ | $a_4$    | $a_5$    | $a_6$    |

Se aplican las DF de $F$ de a una, y se repasan hasta que no haya más cambios.

**$N \to PO$, $O \to N$ y $KM \to L$.** En la columna $N$ no hay dos valores
iguales ($a_1$, $b_{21}$, $b_{31}$), ni en la columna $O$ ($b_{16}$, $b_{26}$,
$a_6$). En $KM$ las filas 2 y 3 coinciden en $M$ pero no en $K$. Ninguna de
las tres se puede aplicar todavía.

**$M \to K$.** Las filas 2 y 3 tienen $a_5$ en $M$, entonces tienen que
coincidir en $K$: la fila 3 toma $a_3$:

|       | N        | P        | K        | L        | M        | O        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $NPK$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $KM$  | $b_{21}$ | $b_{22}$ | $a_3$    | $b_{24}$ | $a_5$    | $b_{26}$ |
| $LOM$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $a_5$    | $a_6$    |

**$NK \to M$.** Las tres filas coinciden en $K$, pero no en $N$. No se puede
aplicar.

**$KM \to L$ (segunda pasada).** Ahora las filas 2 y 3 coinciden en $K$ ($a_3$)
y en $M$ ($a_5$), entonces tienen que coincidir en $L$: la fila 2 toma $a_4$:

|       | N        | P        | K        | L        | M        | O        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $NPK$ | $a_1$    | $a_2$    | $a_3$    | $b_{14}$ | $b_{15}$ | $b_{16}$ |
| $KM$  | $b_{21}$ | $b_{22}$ | $a_3$    | $a_4$    | $a_5$    | $b_{26}$ |
| $LOM$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$    | $a_5$    | $a_6$    |

**Se repasan todas otra vez.** Las columnas $N$ y $O$ siguen sin valores
repetidos, así que $N \to PO$, $O \to N$ y $NK \to M$ no se aplican. $M \to K$
y $KM \to L$ ya no cambian nada. No hay más cambios posibles.

**Conclusión:** no queda ninguna fila con todas "$a$", entonces la
descomposición **tiene pérdida de información**. La fila $NPK$ se vincula con
las otras solo por $K$, y $K$ solo no determina nada ($K^+ = K$).
