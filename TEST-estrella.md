---
titulo: Betelgeuse (α Orionis)
tipo: estrella
cssclasses: [tipo-estrella]
clase_espectral: M1-M2 Ia-ab
magnitud: 0.42
magnitud_absoluta: -5.85
distancia_ly: 642.5
temperatura_K: 3500
radio_solar: 764
constelacion: Orion
tipo_variable: semirregular
coordenadas_asc: "05h 55m 10.3s"
coordenadas_dec: "+07° 24′ 25″"
mejor_temporada: invierno
tags: [estrella, supergigante, roja, variable, Orion]
---

# Betelgeuse — Supergigante Roja

Betelgeuse es una de las estrellas más grandes y luminosas visibles a simple vista. Marca el hombro derecho de la constelación de Orión.

## Características Físicas

Con un radio de unas **764 veces el del Sol**, si se colocara en el centro de nuestro Sistema Solar, su superficie alcanzaría la órbita de Júpiter. Es una de las estrellas más grandes conocidas.

### Variabilidad

Es una variable semirregular con un período principal de ~400 días. Entre 2019 y 2020 experimentó el llamado **Gran Atenuamiento**, cuando su brillo cayó a magnitud +1.6 — el nivel más bajo registrado en su historia observacional.

## Destino Final

Betelgeuse está en las etapas finales de su vida. Cuando agote su combustible, colapsará y explotará como una **supernova**, potencialmente visible de día desde la Tierra. Estimación: en los próximos 100,000 años.

## Datos de Observación

La estrella es visible a simple vista durante los meses de invierno. Con binoculares se puede apreciar su inconfundible tinte rojizo-anaranjado, producto de su baja temperatura superficial (~3500 K).

```python
# Cálculo del radio angular aparente
import numpy as np

distancia_pc = 197        # parsecs
radio_solar_km = 695700   # km
radio_betelgeuse = 764 * radio_solar_km  # km

# Radio angular en milisegundos de arco
radio_angular_mas = (radio_betelgeuse / (distancia_pc * 3.086e13)) * (180/np.pi) * 3600 * 1000
print(f"Radio angular: {radio_angular_mas:.1f} mas")
# Output: ~55 mas (resoluble con VLTI)
```

## Fórmulas Relevantes

Luminosidad de una estrella según la ley de Stefan-Boltzmann:

$$L = 4\pi R^2 \sigma T^4$$

Donde $R$ es el radio estelar, $T$ la temperatura efectiva y $\sigma = 5.67 \times 10^{-8}\ \text{W m}^{-2} \text{K}^{-4}$.

| Parámetro | Valor | Unidad |
|-----------|-------|--------|
| Radio | 764 | R☉ |
| Masa | 16.5–19 | M☉ |
| Luminosidad | ~126,000 | L☉ |
| Temperatura | 3,500 | K |
| Distancia | 642.5 | ly |

> "Una estrella que nos recuerda que el Sol es, en comparación, apenas un grano de arena junto a una naranja."

#estrella #supergigante #variable #Orion
