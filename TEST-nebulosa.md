---
titulo: Nebulosa de Orión (M42)
tipo: nebulosa
cssclasses: [tipo-nebulosa]
subtipo: emisión
catalogo_principal: M42
catalogo_ngc: NGC 1976
constelacion: Orion
magnitud: 4.0
distancia_ly: 1344
dimension_arcmin: "65 × 60"
coordenadas_asc: "05h 35m 17.3s"
coordenadas_dec: "-05° 23′ 28″"
filtros: [UHC, OIII, Ha]
mejor_temporada: invierno
equipo_recomendado: "binoculares 10×50, telescopio 8\""
tags: [nebulosa, Messier, emision, Orion, invierno]
---

# Nebulosa de Orión — M42

La nebulosa de Orión es la región de formación estelar más estudiada del cielo. A simple vista aparece como la estrella central del "puñal" de Orión, pero los binoculares revelan una nube luminosa de gas y polvo.

## Naturaleza y Composición

Es una **nebulosa de emisión**: el gas —principalmente hidrógeno— es ionizado por la intensa radiación ultravioleta del cúmulo del Trapecio (θ¹ Orionis), situado en su interior. Al recombinarse, los electrones emiten fotones en longitudes de onda características.

### El Cúmulo del Trapecio

En el corazón de M42 se encuentra el Trapecio, un cúmulo de estrellas jóvenes y calientes de tipo O y B, con edades inferiores a 300,000 años. Son ellas quienes iluminan y esculpen la nebulosa.

## Observación Visual

Con binoculares 10×50 se percibe claramente como una nubosidad difusa alrededor de la estrella θ¹ Orionis. Un telescopio de 6" o más revela la estructura en alas características y el oscuro talud de polvo conocido como la **Bahía de la Bahía**.

### Filtros Recomendados

- **UHC** (Ultra High Contrast): aumenta contraste en todas las condiciones
- **OIII**: destaca las regiones de mayor ionización
- **Hα**: muestra la extensión completa de la nebulosa

## Astrofotografía

Una de las nebulosas más fotografiadas. Exposiciones de 30s a ISO 1600 con teleobjetivo ya revelan estructura. Para procesado:

```bash
# Apilado con DeepSkyStacker
# Calibración: flats + darks + bias
# Stretch: proceso no lineal (Arcsinh o STF de PixInsight)
dss_batch --lights "M42_*.fit" \
          --darks "dark_*.fit"  \
          --flats "flat_*.fit"  \
          --output M42_stacked.tif
```

## Fórmulas de Emisión

La longitud de onda de la línea Hα (la más importante en nebulosas de emisión):

$$\lambda_{H\alpha} = 656.28\ \text{nm}$$

Energía del fotón emitido en la transición $n=3 \to n=2$:

$$E = h\nu = \frac{hc}{\lambda} = 1.89\ \text{eV}$$

| Línea espectral | Longitud de onda | Ion   |
| --------------- | ---------------- | ----- |
| Hα              | 656.3 nm         | H I   |
| Hβ              | 486.1 nm         | H I   |
| OIII            | 500.7 nm         | O III |
| NII             | 658.4 nm         | N II  |

> "M42 no es solo una nebulosa: es una guardería estelar donde podemos ver, en tiempo real, cómo nacen nuevos soles."

#nebulosa #Messier #emision #Orion
