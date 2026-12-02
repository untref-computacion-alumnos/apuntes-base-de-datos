---
title: Método para resolver ejercicios de normalización
---

# Método para resolver ejercicios de normalización

Esta guía resume el orden de resolución que usan los parciales de normalización
y el [](ejercicio-9.md). Está basada en una resolución entregada y aprobada,
que tiene la ventaja de ser mecánica: siempre se hacen los mismos pasos, en el
mismo orden, y cada resultado sale del anterior. Para la teoría ver
[](../../apuntes/07-dependencias-funcionales.md) y
[](../../apuntes/08-descomposicion-y-formas-normales.md).

Si solo se necesita saber en qué forma normal está una relación o cómo
llevarla a otra, ver [](instructivo-formas-normales.md).

## 1. Clausura de cada atributo

Antes de todo, se calcula $X^+$ para **cada atributo** (y después para los
conjuntos que haga falta). Se escribe cada uno en una línea, indicando la DF
que se usa:

- $A^+ = ACE$ (por $A \to E$ y $A \to C$)
- $C^+ = CD$

Esta lista alcanza para casi todo lo que sigue: claves, atributos extraños,
dependencias redundantes y verificaciones.

## 2. Clave candidata

1. Los atributos que **no aparecen en ningún consecuente** están en toda clave.
2. Se calcula la clausura de ese conjunto **paso a paso**, nombrando la DF
   usada en cada paso, hasta llegar a todos los atributos.
3. Para ver que es **minimal**, se prueba la clausura de cada parte: si
   ninguna alcanza a todos los atributos, es clave.
4. Se anotan los atributos **no clave**: los que no forman parte de ninguna
   clave candidata. Todos los demás son los que "están en alguna clave".

## 3. Forma normal

Se recorre en este orden y se corta en el primer "no":

| Pregunta | Si falla, la relación está en |
|---|---|
| ¿Hay una DF donde un atributo no clave depende de **una parte** de una clave (dependencia parcial)? | 1FN |
| ¿Hay una DF donde un atributo no clave depende de otro no clave, o sea **transitiva** ($A \to C \to D$ con $C$ no superclave)? | 2FN |
| ¿Hay una DF $X \to Y$ con $X$ no superclave pero $Y$ forma parte de una clave? | 3FN |
| Si ninguna falla | FNBC |

Siempre se nombra la DF que causa el problema.

## 4. Recubrimiento minimal

1. **Consecuentes simples:** separar $X \to YZ$ en $X \to Y$ y $X \to Z$.
2. **Atributos extraños:** en $XY \to Z$, $Y$ es extraño si $X^+$ ya contiene
   a $Z$.
3. **Redundantes:** una DF sobra si, sin ella, su antecedente sigue
   determinando su consecuente.

## 5. Descomposición

- **Para 3FN (sin pérdida de información ni de dependencias):** síntesis. Del
  recubrimiento minimal se **agrupan las DF por antecedente**, se crea una
  relación por grupo, se elimina la que quede contenida en otra, y si ninguna
  contiene una clave se agrega una relación con la clave.
- **Para FNBC (sin pérdida de información):** primero se hace la síntesis y
  se mira la forma normal de cada tabla resultante. Las que tengan una DF
  $X \to A$ con $X$ no superclave **de esa tabla** se parten en $X^+$ y
  $R_i - (X^+ - X)$, eliminando las que queden contenidas en otra. Se repite
  hasta que todas estén en FNBC y se verifica qué dependencias se perdieron.

En ambos casos se verifica que la clave de $R$ quede contenida en alguna
relación, o que la intersección de las partes determine a una de ellas.

## 6. Sin pérdida de información

- **Dos tablas:** $R_1 \cap R_2 \to R_1$ o $R_1 \cap R_2 \to R_2$.
- **Tres o más:** _tableau_. Se arma la tabla inicial ("$a_j$" si la columna
  está en la tabla, "$b_{ij}$" si no) y se aplican las DF **de a una**,
  **redibujando la tabla después de cada una**. Se dice qué filas coinciden en
  el antecedente y qué celda se completa. Si alguna fila queda toda con "$a$",
  es sin pérdida; si no, es con pérdida.

## 7. Sin pérdida de dependencias

1. Para cada tabla, escribir las DF que quedan en ella ($L_1, L_2, \dots$).
2. Unir: $L' = L_1 \cup L_2 \cup \dots$
3. Para **cada DF de $F$** calcular el cierre de su antecedente **usando solo
   $L'$** y ver si contiene al consecuente. Marcar ✔ o ✘.
4. Si alguna es ✘, se pierde esa dependencia (nombrarla).

> Cuidado con confundir las dos conclusiones: el _tableau_ habla de pérdida de
> **información**, la verificación con $L'$ habla de pérdida de
> **dependencias**.
