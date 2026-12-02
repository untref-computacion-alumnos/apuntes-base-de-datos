---
title: Parcial de Normalización — Tema 2
---

# Parcial de Normalización: Tema 2

Consignas del Tema 2 del parcial de normalización (2025). Ver los apuntes
[](../../apuntes/07-dependencias-funcionales.md) y
[](../../apuntes/08-descomposicion-y-formas-normales.md) para la teoría.

> Nota: en el original aparecía `M->KM` (dependencia trivial); por analogía con
> el Tema 4 se corrigió a $M \to K$. También se corrigió "3FHBC" por "3FNBC" y
> "tercera forma Formal" por "tercera forma normal".

## Consignas

**1.** Dado $R(H, I, J, K, L, M)$ y el conjunto de dependencias funcionales

$$
F = \{H \to IJ,\ J \to H,\ KM \to L,\ M \to K,\ HK \to M\}
$$

- **a)** ¿Está $R$ en tercera forma normal?
- **b)** ¿Es $F$ minimal?
- **c)** Llevar a la 3FNBC sin pérdida de información.
- **d)** Verificar si en la descomposición resultante se pierden dependencias.
- **e)** Decidir si la descomposición $R_1(H, I, K)$, $R_2(K, M)$ y
  $R_3(L, J, M)$ es sin pérdida de información.

Justificar cada paso.

---

## Resolución

Se sigue el orden de [](../ejercicios/metodo-normalizacion.md): clausuras →
clave → forma normal → recubrimiento minimal → descomposición →
verificaciones.

**Clausura de cada atributo**

- $H^+ = HIJ$ (por $H \to IJ$)
- $I^+ = I$
- $J^+ = JHI$ (por $J \to H$ y luego $H \to IJ$)
- $K^+ = K$
- $L^+ = L$
- $M^+ = MK$ (por $M \to K$) y luego $MKL$ (por $KM \to L$)

$HJ$ son **equivalentes** ($H \to J$ y $J \to H$).

**Claves candidatas.** Ningún atributo queda fuera de los consecuentes, así que
se prueban combinaciones. Se arma $(HK)^+$ paso a paso:

- $(HK)^+ = HK$
- $(HK)^+ = HKIJ$ (por $H \to IJ$)
- $(HK)^+ = HKIJM$ (por $HK \to M$)
- $(HK)^+ = HKIJML$ (por $KM \to L$)

$HK$ es superclave. Se prueba que es minimal con cada parte:
$H^+ = HIJ$ y $K^+ = K$ no tienen todos los atributos. Entonces $HK$ es
clave. Lo mismo con $(HM)^+ = HMIJKL$ (por $H \to IJ$, $M \to K$ y
$KM \to L$): $H^+$ y $M^+ = MKL$ no alcanzan, así que $HM$ también es clave.

Como $H \leftrightarrow J$, se puede reemplazar $H$ por $J$ en cada clave. Las
**claves candidatas** son:

$$
HK,\quad HM,\quad JK,\quad JM
$$

Atributos que forman parte de alguna clave: $H, J, K, M$. Atributos no clave: $I$ y $L$.

### a) ¿Está $R$ en tercera forma normal?

**No.** Para estar en 3FN primero hay que estar en 2FN, y acá hay
**dependencias parciales** (un atributo no clave que depende de una parte de la
clave):

- $H \to I$: $I$ (no clave) depende solo de $H$, que es una parte de la
  clave $HK$.
- $M \to L$: $L$ (no clave) depende solo de $M$, que es una parte de la clave
  $HM$.

Por lo tanto no está en 2FN ni en 3FN: $R$ se encuentra en **1FN**.

### b) ¿Es $F$ minimal?

**No**, por dos motivos:

1. $H \to IJ$ tiene dos atributos en el consecuente: se separa en
   $H \to I$ y $H \to J$.
2. En $KM \to L$ el atributo $K$ es **extraño**: $M^+ = MKL$ ya contiene a $L$
   (porque $M \to K$). Se reemplaza por $M \to L$.

No hay más atributos extraños ($HK \to M$: $H^+ = HIJ$ y $K^+ = K$ no
contienen a $M$) y ninguna DF es redundante: sin $H \to I$ queda
$H^+ = HJ$; sin $H \to J$ queda $H^+ = HI$; sin $J \to H$ queda
$J^+ = J$; sin $M \to K$ queda $M^+ = ML$; sin $M \to L$ queda
$M^+ = MK$; sin $HK \to M$ queda $(HK)^+ = HKIJ$. Por lo tanto:

$$
F_m = \{H \to I,\ H \to J,\ J \to H,\ M \to K,\ M \to L,\ HK \to M\}
$$

### c) Llevar a la 3FNBC sin pérdida de información

Se usa el algoritmo de **síntesis** a partir del recubrimiento minimal
(sección 5.3 del apunte): primero se llega a 3FN sin perder información ni
dependencias, y después se mira si cada tabla está en FNBC.

**1. Recubrimiento minimal.** Es el $F_m$ de la parte b):

$$
F_m = \{H \to I,\ H \to J,\ J \to H,\ M \to K,\ M \to L,\ HK \to M\}
$$

**2. Un esquema por cada antecedente** (agrupando las DF con el mismo
antecedente):

| Antecedente | DF de $F_m$ | Esquema |
| --- | --- | --- |
| $H$ | $H \to I$, $H \to J$ | $(H, I, J)$ |
| $J$ | $J \to H$ | $(J, H)$ |
| $M$ | $M \to K$, $M \to L$ | $(M, K, L)$ |
| $HK$ | $HK \to M$ | $(H, K, M)$ |

Como $(J, H) \subseteq (H, I, J)$, se la elimina por redundante.

**3. Clave.** $(H, K, M)$ contiene a la clave $HK$ de $R$, así que no hace falta
agregar otra tabla:

```text
R1(H, I, J)   F1 = {H → I, H → J, J → H}   claves H, J
R2(M, K, L)   F2 = {M → K, M → L}          clave M
R3(H, K, M)   F3 = {HK → M, M → K}         claves HK, HM
```

**Sin pérdida de información.** El algoritmo lo garantiza porque $R_3$ contiene
una clave de $R$, y se verifica juntando de a dos:

- $R_1 \cap R_3 = H$ y $H \to IJ$ (todo $R_1$). ✔ La junta
  $R_1 \bowtie R_3$ tiene los atributos de las dos: $R_1 \cup R_3 = (H, I, J, K, M)$.
- $(H, I, J, K, M) \cap (M, K, L) = \{K, M\}$: los únicos atributos que están
  en las dos son $K$ y $M$. Lo común determina todo $R_2$: con $M$ se obtienen
  $K$ y $L$ ($M \to K$, $M \to L$), así que se llega a $M, K, L$. ✔

**4. Forma normal de cada tabla.**

- $R_1(H, I, J)$: los antecedentes $H$ y $J$ son clave. **FNBC**. ✔
- $R_2(M, K, L)$: el antecedente $M$ es clave. **FNBC**. ✔
- $R_3(H, K, M)$: en $M \to K$, $M$ **no es superclave** de $R_3$
  ($M^+ = MK$ dentro de $R_3$). **No está en FNBC.** ✘ Sí está en 3FN, porque
  $K$ forma parte de una clave ($HK$).

**5. Llevar $R_3$ a FNBC.** El problema de $R_3(H, K, M)$ es $M \to K$: $M$
determina a $K$ pero no es clave de la tabla. La idea es **sacar esa DF a una
tabla propia** y dejar en $R_3$ solo lo que $M$ no determina. Con $X = M$:

1. **Qué determina $M$ dentro de $R_3$:** $M^+ = MK$ (por $M \to K$; a $H$ no
   llega).
2. **Tabla con la DF problemática:** $X^+ = (M, K)$. Ahí $M$ es clave, así que
   está en FNBC.
3. **Tabla con el resto:** se le quita a $R_3$ lo que $M$ determina, menos el
   propio $M$: $R_3 - (X^+ - X) = (H, K, M) - \{K\} = (H, M)$. Se deja $M$
   para que las dos tablas sigan conectadas.
4. **Sin pérdida de información:** $(M, K) \cap (H, M) = \{M\}$, y $M \to K$
   determina toda $(M, K)$. ✔

Las dos tablas nuevas:

- $(M, K)$: sus atributos ya están todos en $R_2(M, K, L)$, que ya tiene
  $M \to K$. Sería una tabla repetida, así que **se elimina**.
- $(H, M)$: queda como nueva $R_3$. Solo tiene DF triviales. Su única clave es $HM$.
  **FNBC**. ✔

Al quitar $K$ de $R_3$, la DF $HK \to M$ ya no entra en ninguna tabla: es la
dependencia que se pierde (ver d).

Resultado en FNBC:

```text
R1(H, I, J)   F1 = {H → I, H → J, J → H}
R2(M, K, L)   F2 = {M → K, M → L}
R3(H, M)      F3 = {triviales}
```

> En $R_3$ se puede usar $J$ en lugar de $H$, porque son equivalentes.

### d) ¿Se pierden dependencias?

**Después de la síntesis (3FN):** cada DF de $F_m$ quedó dentro de una tabla
($H \to I$, $H \to J$, $J \to H$ en $R_1$; $M \to K$, $M \to L$ en $R_2$;
$HK \to M$ en $R_3$). **No se pierde ninguna.** ✔

**Después de partir $R_3$ (FNBC):** las DF que quedan son
$L' = \{H \to I,\ H \to J,\ J \to H,\ M \to K,\ M \to L\}$. Se verifica cada DF
de $F$ con clausuras **sobre $L'$**:

- $H \to IJ$: $H^+ = HIJ$. ✔
- $J \to H$, $M \to K$: están en $L'$. ✔
- $KM \to L$: $(KM)^+ = KML$ (por $M \to L$). ✔
- $HK \to M$: $(HK)^+ = HKIJ$, **no contiene a $M$**. ✘

**Se pierde $HK \to M$.** Es inevitable si se quiere FNBC: para conservarla
hace falta una tabla $(H, K, M)$, que es justamente la $R_3$ de la síntesis, y
ahí $M \to K$ con $M$ no superclave viola la FNBC (está en 3FN porque $K$ forma
parte de una clave, ver el caso de $R_4$ en la sección 4.4 del apunte). Por eso
la síntesis deja todo en 3FN sin perder nada, y la FNBC cuesta una dependencia.

### e) $R_1(H, I, K)$, $R_2(K, M)$, $R_3(L, J, M)$

¿Es sin pérdida de información? Son tres tablas, así que se usa el _tableau_
(columnas $H, I, J, K, L, M$). Se escribe "$a_j$" cuando la columna $j$ está
en la tabla y "$b_{ij}$" cuando no:

|       | H        | I        | J        | K        | L        | M        |
| ----- | -------- | -------- | -------- | -------- | -------- | -------- |
| $HIK$ | $a_1$    | $a_2$    | $b_{13}$ | $a_4$    | $b_{15}$ | $b_{16}$ |
| $KM$  | $b_{21}$ | $b_{22}$ | $b_{23}$ | $a_4$    | $b_{25}$ | $a_6$    |
| $LJM$ | $b_{31}$ | $b_{32}$ | $a_3$    | $b_{34}$ | $a_5$    | $a_6$    |

Se aplican las DF de $F$ de a una, en el orden en que están escritas, y se dan
vueltas hasta que ninguna cambie nada.

**Primera vuelta**

- **$H \to IJ$:** en la columna $H$ no hay dos valores iguales ($a_1$,
  $b_{21}$, $b_{31}$). No se aplica.
- **$J \to H$:** en la columna $J$ no hay dos valores iguales ($b_{13}$,
  $b_{23}$, $a_3$). No se aplica.
- **$KM \to L$:** hacen falta dos filas que coincidan en $K$ **y** en $M$. Las
  filas 1 y 2 coinciden en $K$ pero no en $M$, y las filas 2 y 3 coinciden en
  $M$ pero no en $K$. No se aplica.
- **$M \to K$:** las filas 2 y 3 tienen $a_6$ en $M$, entonces la fila 3 toma
  $a_4$ en $K$:

|       | H        | I        | J        | K     | L        | M        |
| ----- | -------- | -------- | -------- | ----- | -------- | -------- |
| $HIK$ | $a_1$    | $a_2$    | $b_{13}$ | $a_4$ | $b_{15}$ | $b_{16}$ |
| $KM$  | $b_{21}$ | $b_{22}$ | $b_{23}$ | $a_4$ | $b_{25}$ | $a_6$    |
| $LJM$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$ | $a_5$    | $a_6$    |

- **$HK \to M$:** en la columna $H$ sigue sin haber valores iguales. No se
  aplica.

Hubo un cambio, así que se da otra vuelta.

**Segunda vuelta**

- **$H \to IJ$ y $J \to H$:** siguen sin aplicarse.
- **$KM \to L$:** ahora las filas 2 y 3 coinciden en $K$ ($a_4$) y en $M$
  ($a_6$), entonces la fila 2 toma $a_5$ en $L$:

|       | H        | I        | J        | K     | L        | M        |
| ----- | -------- | -------- | -------- | ----- | -------- | -------- |
| $HIK$ | $a_1$    | $a_2$    | $b_{13}$ | $a_4$ | $b_{15}$ | $b_{16}$ |
| $KM$  | $b_{21}$ | $b_{22}$ | $b_{23}$ | $a_4$ | $a_5$    | $a_6$    |
| $LJM$ | $b_{31}$ | $b_{32}$ | $a_3$    | $a_4$ | $a_5$    | $a_6$    |

- **$M \to K$:** las filas 2 y 3 ya tienen el mismo valor en $K$. No cambia
  nada.
- **$HK \to M$:** no se aplica.

**Tercera vuelta.** Se repasan las cinco DF y ninguna cambia nada: se termina.

> El orden no cambia el resultado. $KM \to L$ no se pudo aplicar en la primera
> vuelta, pero sí en la segunda, después de que $M \to K$ completó la columna
> $K$. Por eso hay que seguir dando vueltas hasta que no haya cambios.

**Conclusión:** no queda ninguna fila con todas "$a$", entonces la
descomposición **tiene pérdida de información**. (La fila $HIK$ solo se vincula
con las demás por $K$, y $K$ no determina nada.)
