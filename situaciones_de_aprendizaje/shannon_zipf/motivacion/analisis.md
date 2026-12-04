# Experimento: compresión (Shannon) y frecuencias de palabras (Zipf)

**Situación de aprendizaje — Matemáticas B, 4.º ESO**
**Tema:** ¿Qué esconden las palabras? De un texto a una gráfica.
**Idea clave:** la *compresión* mide la **información** (entropía, Shannon) y la *frecuencia de palabras* mide la **riqueza léxica** (ley de Zipf). Son dos cosas distintas.

---

## Materiales y fuentes

| Archivo | Contenido | Fuente |
|---|---|---|
| `Ficha_1_Frecuencias_de_palabras25.lyx` | Ficha 1 original (texto variado) | carpeta del aula |
| `Ficha_1_frase_repetida.txt` | Misma frase repetida ("¿QUÉ ESCONDEN LAS PALABRAS?") hasta ocupar 34.743 bytes | creado para el experimento |
| `despacito.txt` | Letra completa de *Despacito* (Luis Fonsi ft. Daddy Yankee) | letras.com |
| `quijote_capitulo1.txt` | Capítulo I de *Don Quijote de la Mancha* (texto limpio, sin notas) | Centro Virtual Cervantes (cvc.cervantes.es) |
| `despacito_repetido.txt` | Letra de *Despacito* repetida hasta ocupar 10.756 bytes (igual que el capítulo I) | creado para el experimento |

Los archivos `.gz` son las versiones comprimidas con `gzip -9` de cada texto.

---

## Experimento 1: mismo tamaño en disco, compresión muy distinta

Se creó un archivo del **mismo tamaño exacto** que la Ficha 1 (34.743 bytes) pero lleno de una sola frase repetida.

| Archivo | Original | `.gz` (gzip -9) | Reducción |
|---|---|---|---|
| Ficha 1 (texto variado) | 34.743 B | 3.871 B | −88,8 % |
| Frase repetida | 34.743 B | **181 B** | −99,4 % |

La Ficha 1 comprimida pesa **unas 21 veces más** que el archivo repetido (3.871 B vs 181 B).

**Conclusión:** a igual tamaño, el texto repetitivo se comprime casi por completo porque es puro patrón (redundancia). Cuanto más predecible es un texto, menos información nueva aporta y menos ocupa comprimido.

---

## Experimento 2: Despacito vs. capítulo I del Quijote

### 2.1 Compresión (información / entropía de Shannon)

`despacito_repetido.txt` y `quijote_capitulo1.txt` ocupan **exactamente lo mismo en disco** (10.756 bytes):

| Archivo | Original | `.gz` (gzip -9) | Reducción |
|---|---|---|---|
| Despacito repetido (letra ×4) | 10.756 B | **1.111 B** | −89,6 % |
| Quijote, capítulo I | 10.756 B | **4.818 B** | −55,2 % |

El Quijote comprimido pesa **unas 4,3 veces más** que la canción repetida. La letra repetida es predecible (el compresor la guarda una vez y la referencia); el Quijote apenas se deja reducir porque casi cada palabra es información nueva.

### 2.2 Frecuencias de palabras (riqueza léxica / Zipf)

Conteo: minúsculas, acentos eliminados, palabras = secuencias de letras.

| Métrica | Despacito (466 pal.) | Quijote cap. I (1.888 pal.) | Despacito repetido (1.864 pal.) |
|---|---|---|---|
| Palabras distintas | 179 | **710** | 180 |
| Riqueza global (distintas / total) | 0,384 | 0,376 | **0,097** |
| Distintas en las primeras 456 palabras | 179 (0,393) | **251 (0,550)** | 179 (0,393) |
| Palabras que aparecen 1 sola vez (hapax) | 92 (51,4 %) | **502 (70,7 %)** | 1 (0,6 %) |
| Longitud media de palabra | 4,45 letras | 4,37 letras | 4,44 letras |

**Palabras más frecuentes:**

| Despacito | Veces | % | | Quijote cap. I | Veces | % |
|---|---|---|---|---|---|---|
| que | 22 | 4,72 % | | de | 122 | 6,46 % |
| tu | 18 | 3,86 % | | y | 105 | 5,56 % |
| uoh | 18 | 3,86 % | | que | 89 | 4,71 % |
| a | 15 | 3,22 % | | el | 54 | 2,86 % |
| quiero | 12 | 2,58 % | | a | 43 | 2,28 % |
| despacito | 11 | 2,36 % | | en | 38 | 2,01 % |
| sube | 10 | 2,15 % | | la / su | 35 | 1,85 % |

En ambos textos dominan las palabras cortas y funcionales (de, y, que, a...), y la frecuencia cae rápidamente con el rango: es la **ley de Zipf** (frecuencia ≈ 1/rango). La diferencia es la cola: el 70,7 % del vocabulario del Quijote aparece una sola vez, frente al 51,4 % de la canción.

---

## Experimento 3: comparación equilibrada a 447 palabras (presentación de motivación)

Misma longitud exacta (447 palabras según `wc -w`) para comparar compresión y riqueza sin sesgo de tamaño.

| Texto | Palabras | Original | `.gz` (gzip -9) | Reducción | Distintas V | Riqueza V/N | H (bits/pal.) |
|---|---|---|---|---|---|---|---|
| Cervantes, cap. I (primeras 447) | 447 | 2.593 B | 1.342 B | −48,2 % | 246 | 0,55 | 7,08 |
| Despacito (letra completa) | 447 | 2.633 B | 980 B | −62,8 % | 177 | 0,40 | 6,88 |

Archivos: `cervantes_447palabras.txt`, `despacito_letra_447palabras.txt` (y sus `.gz`).

**Lectura (solo para el docente; en clase se deja como hipótesis):** a igual número de palabras, el texto menos rico en palabras distintas (Despacito) comprime bastante más (980 B frente a 1.342 B) y tiene menos entropía (6,88 frente a 7,08 bits/palabra).

Presentación: `presentacion_motivacion.lyx` / `presentacion_motivacion.pdf` (beamer, 6 diapositivas, sin conclusiones; la última invita a hipotetizar en clase).

---

## Conclusiones

1. **Compresión ↔ información (Shannon).** Dos archivos del mismo tamaño pueden comprimirse a tamaños muy distintos: el que tiene más repetición (menos entropía) ocupa mucho menos comprimido. El Quijote resiste la compresión (4.818 B) porque su texto es menos predecible que la letra repetida (1.111 B).
2. **Riqueza ↔ variedad léxica (Zipf).** A igual número de palabras (456), el Quijote usa 251 palabras distintas frente a 179 de Despacito. Repetir un texto **no** aumenta su riqueza: `despacito_repetido.txt` tiene 1.864 palabras pero solo 180 distintas (riqueza 0,097); solo aumenta su tamaño y su compresibilidad.
3. Ojo con la trampa estadística: la riqueza global (distintas/total) **disminuye al crecer el texto**, por eso la comparación justa es a igual longitud (las primeras 456 palabras), y ahí el Quijote gana claramente (0,55 vs 0,39).

## Cómo reproducirlo

```bash
# repetir un texto hasta un tamaño exacto (bytes)
yes "¿QUÉ ESCONDEN LAS PALABRAS?" | head -c 34743 > frase_repetida.txt
# comprimir al máximo
 gzip -9 -k archivo.txt
# ver tamaños comprimidos
gzip -l archivo.txt.gz
```
