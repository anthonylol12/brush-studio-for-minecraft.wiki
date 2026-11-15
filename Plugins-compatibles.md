# Plugins compatibles

La app no inventa comandos: todo procede de la documentación oficial de cada plugin y, en varios casos, de tutoriales en vídeo. Cada comando lleva su fuente y un estado.

| Plugin | Qué ofrece la app | Estado |
|---|---|---|
| **FastAsyncWorldEdit (FAWE)** | Comandos de pincel, máscaras y patrones | Verificado |
| **WorldEdit** | Comandos de pincel, máscaras y patrones | Verificado |
| **Arceon** | `/arcbrush boulder` y `cube` (también `/ab` o `//ab`); el resto usa los comandos de FAWE. Sintaxis de `//terragen` y `//loft` en la Enciclopedia | Verificado |
| **FastAsyncVoxelSniper** | `/b bb`, `/b e melt`, `/b e fill`, `/b over` | Parcial (la propia wiki avisa de partes desactualizadas) |
| **ezEdits** | Comandos extra (`//ezspline`, `//ezbrush`) y símbolos | Parcial |
| **goPaint / goPaintAdvanced** | Receta de menú (pasos de su interfaz) | Parcial / Verificado |
| **goBrush** | Receta de menú | Parcial (sin documentación oficial) |
| **Axiom** | Receta de menú y guía de interfaz | Verificado |
| **DBTools for Axiom** | Guía de interfaz y receta para Erosion | Verificado |
| **Railway Tools for Axiom** | Guía de interfaz | Verificado |

## Qué significan los estados

- **Verificado**: comprobado en la documentación oficial (y, a veces, en vídeo). No significa probado en su servidor.
- **Parcial**: parte de la sintaxis o de los valores no está confirmada.
- **Sin equivalencia**: el plugin no tiene esa función; la app la simula pero no la incluye en el comando.

## Recetas de menú

goPaint, goBrush y Axiom se manejan desde un menú, no con comandos. Para ellos la pestaña **Comando** muestra los pasos equivalentes al pincel actual. Por ejemplo, un disco vertical en goPaint se convierte en «pincel Disk con eje z».

## Comandos que conviene comprobar en su servidor

- Los límites de radio dependen de la configuración del servidor.
- Las máscaras de pared (`#wall`) y de pendiente solo existen en FAWE.
- En VoxelSniper, `/v` puede variar según la versión.

Siguiente: [[Atajos de teclado|Atajos-de-teclado]]
