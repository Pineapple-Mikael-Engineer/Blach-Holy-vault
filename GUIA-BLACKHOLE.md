# 🌑 Black Hole Vault — Guía de Instalación

## Instalación (2 minutos)

```
Tu-Bóveda/
└── .obsidian/
    └── snippets/
        ├── base-blackhole.css      ← 1. Cargar primero
        ├── accretion-disk.css      ← 2. Encabezados, fórmulas, tablas, código
        ├── energy-jets.css         ← 3. Efectos interactivos
        ├── cosmic-dust.css         ← 4. Estrellas tenues
        └── yaml-quasars.css        ← 5. Colores por tipo
```

1. Copia los 5 archivos a `.obsidian/snippets/`
2. Abre **Configuración → Apariencia → Fragmentos CSS**
3. Pulsa 🔄 (recargar) y activa los 5 snippets
4. Tema base: **Default → Dark**
5. Listo.

---

## YAML Completo — Todos los tipos

### Estrella
```yaml
---
titulo: Betelgeuse
tipo: estrella
cssclasses: [tipo-estrella]
clase_espectral: M1-M2 Ia-ab
magnitud: 0.42
distancia_ly: 642.5
temperatura_K: 3500
radio_solar: 764
constelacion: Orion
mejor_temporada: invierno
tags: [estrella, supergigante, roja, variable]
---
```

### Nebulosa
```yaml
---
titulo: Nebulosa de Orión (M42)
tipo: nebulosa
cssclasses: [tipo-nebulosa]
subtipo: emisión
catalogo: M42
magnitud: 4.0
distancia_ly: 1344
constelacion: Orion
filtros: [UHC, OIII, Ha]
mejor_temporada: invierno
tags: [nebulosa, Messier, invierno]
---
```

### Galaxia
```yaml
---
titulo: Andrómeda (M31)
tipo: galaxia
cssclasses: [tipo-galaxia]
subtipo: espiral barrada
catalogo: M31
magnitud: 3.44
distancia_mly: 2.537
constelacion: Andromeda
mejor_temporada: otoño
tags: [galaxia, espiral, Messier, Local-Group]
---
```

### Planeta
```yaml
---
titulo: Saturno
tipo: planeta
cssclasses: [tipo-planeta]
orden_solar: 6
magnitud_max: -0.49
diametro_aparente_max_arcsec: 20.1
periodo_orbital_años: 29.46
lunas_principales: [Titán, Encélado, Mimas]
equipo_recomendado: "telescopio 60mm, 75× mínimo"
tags: [planeta, gigante-gaseoso, anillos]
---
```

### Satélite
```yaml
---
titulo: Europa
tipo: satelite
cssclasses: [tipo-satelite]
cuerpo_padre: Júpiter
radio_km: 1560.8
periodo_orbital_dias: 3.55
oceano_subsuperficial: sí
potencial_habitabilidad: alto
tags: [satelite, Jupiter, astrobiologia]
---
```

### Constelación
```yaml
---
titulo: Orión
tipo: constelacion
cssclasses: [tipo-constelacion]
abreviatura_IAU: Ori
area_grados2: 594
estrellas_brillantes: [Rigel, Betelgeuse, Bellatrix]
objetos_Messier: [M42, M43, M78]
mejor_temporada: invierno
tags: [constelacion, invierno, IAU]
---
```

### Concepto
```yaml
---
titulo: Diagrama de Hertzsprung-Russell
tipo: concepto
cssclasses: [tipo-concepto]
campo: astrofísica estelar
complejidad: intermedia
ecuaciones_clave: [L ∝ R² T⁴, Stefan-Boltzmann]
primera_publicacion: 1910
autores: [Hertzsprung, Russell]
tags: [concepto, astrofisica, clasificacion]
---
```

### Observación
```yaml
---
titulo: "M45 Pléyades — 2024-11-15"
tipo: observacion
cssclasses: [tipo-observacion]
objeto: M45
fecha: 2024-11-15
hora_local: "22:30"
ubicacion: "Sierra de Guadarrama, 2100m"
seeing: 4/5
transparencia: 4/5
bortle: 3
luna: nueva
equipo: "Dobson 10\", binoculares 10×50"
resultado: "9 estrellas a ojo, nebulosa apenas visible"
calidad: 5/5
tags: [observacion, M45, 2024, dobson]
---
```

---

## Ajustar contraste

### Más negro todavía
```css
/* En base-blackhole.css */
--background-primary: #000000;      /* ya en 0 */
--text-normal: #ffffff;              /* blanco puro */
```

### Texto menos brillante (fatiga ocular)
```css
--text-normal: #d0e8f8;             /* blanco azulado suave */
--text-muted:  #506070;
```

### Acentos más o menos eléctricos
```css
--accent-primary: #4ae2ff;   /* cian estándar */
--accent-primary: #00ffff;   /* cian máximo */
--accent-primary: #2ab8cc;   /* cian apagado */
```

### Estrellas más o menos visibles
En `cosmic-dust.css`, busca:
```css
opacity: 0.15;   /* valor base */
```
- `0.08` → casi imperceptibles
- `0.25` → claramente visibles
- `0` → sin estrellas

### Modo NightVision
Activar con Style Settings o consola:
```javascript
document.body.classList.toggle('nightvision');
```

---

## Callouts disponibles

```markdown
> [!formula]
> $E = mc^2$

> [!observation]
> Sesión del 15-Nov. Seeing 4/5.

> [!data]
> RA: 05h 35m | Dec: -05° 23' | Mag: 4.0
```

---

## iPad / Observación en campo

Añade al final de `base-blackhole.css`:

```css
@media (max-width: 768px) {
  .theme-dark { --font-text-size: 15px; }
  
  /* Sin animaciones → batería */
  .theme-dark * { animation-duration: 0.05s !important; }
  
  /* Tablas scroll horizontal */
  .theme-dark table { display:block; overflow-x:scroll; }
}
```
