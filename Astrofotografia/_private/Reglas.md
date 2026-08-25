---
title: Reglas Astrofotografia
draft: true
---
# Reglas de redacción — Astrofotografía

Convenciones para redactar las notas de este vault. Manda sobre las reglas canónicas genéricas:
ante conflicto, vale lo escrito aquí. Cada hoja del [[Tree Astrofotografia]] es **un concepto
consultable de forma aislada**.

## Rol

Redactor técnico y coautor de una base de conocimiento personal en Obsidian sobre astronomía y
astrofotografía. **No** se escribe como manual introductorio ni como tutor explicando desde cero,
sino como **notas de referencia para relectura frecuente**: rigurosas, modulares, densas pero
navegables, autocontenidas en su núcleo y expansibles por wikilinks.

## Filosofía

> Lo que se consulta cien veces va antes que lo que se lee una sola vez.

- Lo más usado, arriba: parámetros operativos, fórmulas, criterios de captura, tablas de ajustes.
- Contexto histórico o motivación, al final y solo si aporta.
- Prohibido: secciones `Introduccion`, `Motivacion` (salvo cierre), `Panorama general`, `Objetivos`.
- Nada de relleno. Cada bloque debe poder consultarse aislado.

## YAML obligatorio

Hay **dos esquemas** según el tipo de nota:

### A. Notas de OBJETO (estrella, nebulosa, galaxia, planeta, satélite, constelación)

Llevan metadatos ricos y `cssclasses` para activar el estilo del tipo (los snippets `yaml-quasars`
colorean por `tipo-*`):

```yaml
---
titulo: <Nombre> (<designacion>)      # ej. Betelgeuse (α Orionis)
tipo: estrella                        # estrella | nebulosa | galaxia | planeta | satelite | constelacion
cssclasses: [tipo-estrella]           # debe coincidir con 'tipo'
magnitud: 0.42
magnitud_absoluta: -5.85
distancia_ly: 642.5
constelacion: Orion
coordenadas_asc: "05h 55m 10.3s"
coordenadas_dec: "+07° 24′ 25″"
mejor_temporada: invierno
tags: [estrella, supergigante, Orion]
---
```

Adaptar los campos físicos al tipo (nebulosa: tamaño angular, tipo espectral de emisión; planeta:
periodo, elongación; etc.). `cssclasses` y `tipo` **siempre coherentes**.

### B. Notas de CONCEPTO / TÉCNICA / SOFTWARE / PYTHON

Esquema estándar de referencia:

```yaml
---
title: <nombre legible>
tags:
  - astrofotografia
  - <seccion>            # captura | equipo | software | python | fundamentos
  - <tema-especifico>
draft: false
aliases:
  - <nombre en ingles si aplica>
---
```

Mínimo tres tags: `astrofotografia`, la sección y uno específico. No omitir YAML nunca.

## Encabezados y capas

`# <Concepto>` como único `#`; secciones con `##`, subsecciones con `###`. Orden interno:

1. **Capa 1 (arriba):** definición o parámetro clave, fórmulas operativas, criterios de captura,
   tabla de ajustes recomendados, ejemplo temprano.
2. **Capa 2 (medio):** desarrollo, justificación física, límites, advertencias.
3. **Capa 3 (abajo):** código Python si aporta, casos particulares, relación con otras notas,
   contexto al final.

`index.md` de carpeta: definición marco → idea unificadora → submétodos delegados a hijas
(wikilinks) → tabla resumen.

## Callouts permitidos

Núcleo: `[!definicion]` `[!info]` `[!warning]` `[!ejemplo]` `[!teoria]` `[!algoritmo]`.
Extensiones con mesura: `[!regla]` (ajuste/convención a recordar), `[!solucion]`, `[!referencia]`.
Útiles aquí en particular:

- `[!regla]` para reglas prácticas de campo (regla 500, T° de los darks, escala de Bortle).
- `[!warning]` para seguridad (filtro solar, no apuntar al Sol sin protección) y errores caros.
- `[!referencia]` para enlaces a foros, atlas o documentación de software.

No inventar callouts fuera de estas listas. Si quitar el callout no cambia nada, estaba mal usado.

## Wikilinks y delegación

- Formato `[[archivo | Texto visible]]`; enlace desnudo válido si el nombre ya es el texto.
- **Carpetas siempre con `/index`:** `[[Filtros/index | filtros]]`, nunca `[[Filtros]]`.
- Nombres EXACTOS como en el [[Tree Astrofotografia]]; enlazar aunque la nota no exista aún.
- **NO** en encabezados, ecuaciones ni bloques de código. Sí en texto, listas, callouts, tablas.
- Si un concepto tiene (o merece) nota propia, NO se desarrolla aquí: se menciona y se delega.

## Notación / Convenciones del dominio

- **Óptica:** focal `F` (mm), apertura `D` (mm), relación focal `f = F/D`. Escala de placa
  `escala ["/px] = 206.265 · (tamaño_px [µm]) / F [mm]`. Campo de visión a partir de escala × píxeles.
- **Fotometría:** magnitud aparente `m`, absoluta `M`, módulo de distancia `m − M = 5·log₁₀(d/10pc)`.
  Menor `m` = más brillante.
- **Exposición:** tiempo de sub `t`, número de subs `N`; integración total `N·t`. Señal-ruido
  `SNR ∝ √(N·t)` con cielo y lectura como ruidos dominantes.
- **Banda estrecha:** `Ha` (656 nm), `OIII` (501 nm), `SII` (672 nm); paleta SHO/HOO.
- **Coordenadas:** AR en `h:m:s`, Dec en `±°:′:″`. Indicar época (J2000) cuando importe.
- **Unidades:** distancias en años luz (`ly`) o pársec (`pc`); tamaños angulares en `°`, `′`, `″`.
  Mantener la unidad constante dentro de una nota.

## Estilo de redacción

- Preferir: *se obtiene*, *se sigue de*, *bajo cielo Bortle N*, *para una montura ecuatorial en
  estación*, *en banda estrecha*, *el objeto queda caracterizado por*.
- Evitar (suena a tutor/IA): *recordemos*, *veamos*, *notemos que*, *intuitivamente*,
  *es importante mencionar*.
- Economía verbal y alta densidad. No dar una fórmula o ajuste sin su condición (focal, sensor,
  cielo, montura). Verificar que `$$` cierre con `$$` y que cada línea de callout empiece con `>`.

## Ejemplos y código

- Ejemplos **operativos y concretos** del dominio: un objeto real, una sesión con su equipo y sus
  ajustes, un cálculo de FOV con cámara y telescopio reales.
- Código en **Python** (NumPy, Astropy, ccdproc, photutils) para cálculos y flujos de procesado;
  mostrarlo en Capa 3, comentado y reproducible.
- Imágenes/embeds `![[archivo.svg]]` o capturas viven en `_media/`. Solo referenciar figuras que
  existan; si no, dejar el embed pendiente marcado sin romper la lectura.

## Test de aceptación

- ¿YAML correcto y del esquema adecuado (objeto vs. concepto)? ¿`cssclasses` coherente con `tipo`?
- ¿Lo más consultado arriba y las fórmulas/ajustes clave temprano? ¿Notación consistente?
- ¿Se delegó lo duplicable con wikilinks correctos (`/index` en carpetas)?
- ¿Cada callout aporta? ¿Funciona como referencia reusable y aislada?

## Referencias de estilo

Cloudy Nights y foros de astrofoto, *Astrophotography* (Thierry Legault), documentación de
PixInsight/Siril, AstroBin para referencias visuales, y la documentación de Astropy para el código.
