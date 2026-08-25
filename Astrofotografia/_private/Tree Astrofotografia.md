---
title: Tree Astrofotografia
draft: true
---
# Tree

```tree
Astrofotografia/
│
├── 1 Fundamentos Astronomicos/
│   ├── index.md
│   ├── Esfera Celeste y Coordenadas/
│   │   ├── index.md
│   │   ├── Coordenadas Ecuatoriales Ascension Declinacion.md   # AR (h:m:s), Dec (°)
│   │   ├── Coordenadas Horizontales Altura Azimut.md
│   │   ├── Movimiento Diurno y Tiempo Sidereo.md               # 15°/h; LST para apuntar
│   │   └── Magnitud Aparente y Absoluta.md                     # m - M = 5 log(d/10)
│   ├── Mecanica Celeste/
│   │   ├── index.md
│   │   ├── Leyes de Kepler.md
│   │   └── Fases Lunares y Efemerides.md                       # ventanas sin Luna
│   └── Luz y Espectro/
│       ├── index.md
│       ├── Espectro Electromagnetico.md
│       ├── Clasificacion Espectral Estelar.md                  # O B A F G K M
│       └── Corrimiento al Rojo.md                              # z = Δλ/λ
│
├── 2 Objetos del Cielo/                                        # notas con cssclasses tipo-*
│   ├── index.md                                                # Clasificacion de Objetos (madre)
│   ├── Estrellas/
│   │   ├── index.md
│   │   ├── Secuencia Principal.md
│   │   ├── Gigantes y Supergigantes.md                         # tipo-estrella (ej. Betelgeuse)
│   │   ├── Enanas Blancas.md
│   │   ├── Estrellas Variables.md                              # periodo, amplitud
│   │   └── Sistemas Binarios y Multiples.md
│   ├── Cielo Profundo/
│   │   ├── index.md
│   │   ├── Nebulosas/
│   │   │   ├── index.md
│   │   │   ├── Nebulosas de Emision.md                         # tipo-nebulosa; Ha OIII SII
│   │   │   ├── Nebulosas de Reflexion.md
│   │   │   ├── Nebulosas Planetarias.md
│   │   │   └── Nebulosas Oscuras.md
│   │   ├── Galaxias/
│   │   │   ├── index.md
│   │   │   ├── Espirales.md                                    # tipo-galaxia
│   │   │   ├── Elipticas e Irregulares.md
│   │   │   └── Grupo Local.md
│   │   └── Cumulos/
│   │       ├── index.md
│   │       ├── Cumulos Abiertos.md
│   │       └── Cumulos Globulares.md
│   ├── Sistema Solar/
│   │   ├── index.md
│   │   ├── Planetas.md                                         # tipo-planeta
│   │   ├── Luna.md                                             # tipo-satelite
│   │   ├── Sol.md                                              # SOLO con filtro solar
│   │   ├── Cometas y Asteroides.md
│   │   └── Satelites Artificiales e ISS.md                     # tipo-satelite; pases
│   └── Constelaciones/
│       ├── index.md                                           # tipo-constelacion
│       ├── Asterismos y Estrellas Guia.md
│       └── Constelaciones por Temporada.md
│
├── 3 Tecnicas de Captura/                                      # como tomar fotos: que si / que no
│   ├── index.md
│   ├── Tipos de Astrofotografia/                               # nota 'Tipos de Fotografia'
│   │   ├── index.md
│   │   ├── Gran Campo y Nightscape.md
│   │   ├── Cielo Profundo.md
│   │   ├── Planetaria y Lunar.md                              # lucky imaging
│   │   └── Solar.md
│   ├── Exposicion/
│   │   ├── index.md
│   │   ├── Triangulo ISO Apertura Tiempo.md
│   │   ├── Regla 500 y Trazas Estelares.md                    # t_max ≈ 500 / focal
│   │   ├── Histograma y Exposicion a la Derecha.md            # ETTR
│   │   └── Tiempo Total de Integracion.md                     # SNR ∝ √(N·t)
│   ├── Frames de Calibracion/
│   │   ├── index.md
│   │   ├── Lights.md
│   │   ├── Darks.md                                           # misma T°, ISO, tiempo
│   │   ├── Flats.md                                           # corrige vignetting y polvo
│   │   └── Bias y Dark Flats.md
│   ├── Enfoque y Seguimiento/
│   │   ├── index.md
│   │   ├── Mascara de Bahtinov.md
│   │   ├── Guiado y Autoguiado.md                             # PHD2
│   │   └── Dithering.md
│   └── Errores Comunes/                                       # que NO hacer
│       ├── index.md
│       ├── Sobreexposicion y Recorte de Altas Luces.md
│       ├── Contaminacion Luminica.md                         # escala Bortle
│       └── Trailing por Mal Seguimiento.md
│
├── 4 Equipo/
│   ├── index.md
│   ├── Camaras/
│   │   ├── index.md
│   │   ├── DSLR y Mirrorless.md
│   │   ├── Camaras Astronomicas Dedicadas.md                  # CMOS mono / color, cooled
│   │   └── Sensor Ruido y Ganancia.md                         # read noise, gain, full well
│   ├── Opticas/
│   │   ├── index.md
│   │   ├── Telescopios Refractores.md
│   │   ├── Telescopios Reflectores.md
│   │   ├── Relacion Focal y Apertura.md                       # f = F / D
│   │   └── Objetivos Fotograficos.md
│   ├── Monturas/
│   │   ├── index.md
│   │   ├── Montura Ecuatorial.md
│   │   ├── Puesta en Estacion Alineacion Polar.md
│   │   └── Star Trackers Portatiles.md
│   └── Filtros/
│       ├── index.md
│       ├── Filtros de Banda Estrecha.md                       # Ha, OIII, SII
│       ├── Filtros Anticontaminacion.md                       # UHC, L-Pro
│       └── Filtros Solares.md                                 # seguridad
│
├── 5 Software/
│   ├── index.md
│   ├── Captura/
│   │   ├── index.md
│   │   ├── NINA.md
│   │   └── SharpCap.md
│   ├── Apilado/
│   │   ├── index.md
│   │   ├── DeepSkyStacker.md
│   │   └── Siril.md
│   ├── Procesado/
│   │   ├── index.md
│   │   ├── PixInsight Flujo Basico.md
│   │   ├── GIMP y Photoshop para Astro.md
│   │   └── StarNet Separacion de Estrellas.md
│   └── Planificacion/
│       ├── index.md
│       ├── Stellarium.md
│       └── Planificadores de Sesion.md                        # Telescopius, Astrospheric
│
├── 6 Procesado con Python/
│   ├── index.md
│   ├── Librerias/
│   │   ├── index.md
│   │   ├── NumPy Imagenes como Arrays.md
│   │   ├── Astropy.md
│   │   ├── Manejo de Archivos FITS.md
│   │   ├── Matplotlib Visualizacion.md
│   │   └── ccdproc y photutils.md
│   ├── Flujos/
│   │   ├── index.md
│   │   ├── Calibracion Master Dark y Flat.md
│   │   ├── Alineacion y Apilado.md                            # astroalign
│   │   └── Estiramiento de Histograma.md                      # asinh, STF
│   └── Calculos Utiles/
│       ├── index.md
│       ├── Campo de Vision y Escala de Pixel.md               # escala = 206.265 · px / focal
│       └── Relacion Senal Ruido SNR.md
│
├── 7 Ejemplos y Practica/
│   ├── index.md
│   ├── Sesiones de Observacion.md                             # tipo-observacion; bitacora
│   ├── Plantilla Objeto Fotografiado.md
│   └── Galeria de Resultados.md
│
└── 8 Apuntes Sueltos/                                         # cajon de sastre sin clasificar
    └── (cualquier nota que aun no clasificas)
```
