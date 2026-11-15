# Guía de módulos

| Módulo | Para qué sirve |
|---|---|
| **Brush Studio** | Todas las herramientas: formas, pintura y terraformación. |
| **Paint Brushes** | Pintar superficie, dispersar y salpicar materiales. |
| **Terraforming** | Suavizar, elevar, hundir, gravedad, erosionar, dilatar y mezclar terreno. |
| **Masks** | Decidir qué bloques puede tocar el pincel; también la máscara global (/gmask). |
| **Patterns** | Patrones ponderados, paletas por estilo, paletas propias y degradados. |
| **Shapes** | Las 11 formas (esfera, cilindro, cubo, disco, cono, plano, anillo, línea, curva, orgánica y personalizada). |
| **Command Lab** | Pegar un comando y convertirlo en controles visuales, o al revés. |
| **Comandos extra** | Comandos que no son pinceles (selección, portapapeles, historial…) de cada plugin. |
| **Símbolos y sintaxis** | Operadores y prefijos de máscaras y patrones, con su compatibilidad. |
| **Enciclopedia** | Fichas de cada plugin, guías de interfaz y explicaciones de conceptos. |
| **Material Library** | Catálogo de 218 bloques y el **Material Analyzer**. |
| **3D Simulation** | Escenarios, simulación por etapas, comparador A/B y Workflow Builder. |
| **Compatibility Center** | Matriz de compatibilidad, conversor entre plugins, versiones y extensiones. |
| **Performance Manager** | Límites de bloques por operación y de vista previa. |
| **Project Manager** | Proyectos, ejemplos, layouts, atajos y restablecer. |

## Formas y ruido

Las formas con un **punto naranja** en la esquina del botón no generan comando en el plugin elegido: solo se simulan. La sección **Ruido** deforma el borde de la forma o reparte los materiales en manchas. La deformación de la forma es solo de simulación. El reparto de materiales, con dos o más bloques, se exporta a FAWE y Arceon como patrón de ruido: elija el tipo en **Tipo en FAWE** (Perlin, Simplex, Ridged multifractal o Voronoi). Ejemplo: `//brush sphere #perlin[5][stone_bricks,cobblestone] 6`. FAWE usa su propio ruido, así que el resultado no coincide bloque a bloque con la vista previa.

## Máscaras

Además de permitir, excluir, «encima de», superficie, altura y probabilidad, puede filtrar por **cara expuesta** (arriba, abajo o pared), **pendiente**, **adyacencia** y **distancia** al punto de impacto. Lo que un plugin no admite se marca como «Sin equivalencia» y no aparece en el comando.

## Command Lab

Pegue un comando (por ejemplo `//brush sphere 50%stone,50%andesite 5`) y pulse **Interpretar y cargar en controles**: la app reconstruye el pincel, indica el plugin probable y conserva sin tocar lo que no entiende.

## Material Analyzer

En **Material Library**, pulse **Analizar escenario** o **Analizar paleta del pincel**. Verá porcentajes, contrastes y transiciones bruscas, con recomendaciones de materiales intermedios según el **estilo** (natural, medieval, moderno…). **Vista previa** muestra el cambio sin aplicarlo; usted lo acepta o lo rechaza.

## Comparador A/B

En **3D Simulation → Comparador A/B**, compare el pincel actual con otro de la biblioteca sobre la misma maqueta, en dos visores sincronizados.

## Escenarios propios

Modifique el terreno y pulse **Guardar como escenario…**. Los escenarios propios se pueden renombrar, exportar e importar desde **3D Simulation → Escenario**.

## Restablecer

En **Project Manager**: **Restablecer herramienta** (solo parámetros), **Limpiar escenario** (vuelve a la maqueta) y **Reset completo** (ofrece una copia de seguridad antes).

Siguiente: [[Plugins compatibles|Plugins-compatibles]]
