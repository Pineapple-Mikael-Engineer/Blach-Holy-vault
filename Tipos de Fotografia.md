# 🌌 Astrofotografía — Tipos de Imágenes y Stacking

## 📸 1. Tipos de fotografías en astrofotografía

En astrofotografía no se toma **una sola foto**, sino **varios tipos de imágenes**, cada una con un propósito específico dentro del procesado.

---

## 🟢 1.1 Lights (Imágenes principales)

> Son las fotografías del cielo nocturno.

### 🔹 ¿Qué contienen?
- Estrellas
- Nebulosas
- Galaxias
- Ruido (térmico, electrónico, del cielo)

### 🔹 ¿Para qué sirven?
- Son la **señal real**
- Todo el resultado final depende de ellas

### 🔹 Cómo se toman
- Cámara apuntando al cielo
- Parámetros constantes:
  - ISO
  - Tiempo de exposición
  - Enfoque
- Se toman **muchas** fotos

### 🔹 Regla clave
> **Más fotos = mejor imagen final**

---

## ⚫ 1.2 Darks (Imágenes oscuras)

> Capturan el **ruido térmico** del sensor.

### 🔹 ¿Qué contienen?
- Ruido por temperatura
- Pixeles calientes
- Patrón fijo del sensor

### 🔹 ¿Qué NO contienen?
- Luz
- Estrellas

### 🔹 Cómo se toman
- Mismo ISO y exposición que los *lights*
- **Tapa puesta**
- Misma temperatura (importante)

### 🔹 ¿Para qué sirven?
- Se restan a los *lights*
- Eliminan ruido sistemático

---

## ⚪ 1.3 Bias (Imágenes de sesgo)

> Capturan el **ruido electrónico mínimo** del sensor.

### 🔹 ¿Qué contienen?
- Offset electrónico
- Lectura del sensor

### 🔹 Cómo se toman
- Exposición mínima posible
- ISO igual a los *lights*
- Tapa puesta

### 🔹 ¿Para qué sirven?
- Corrigen errores de lectura
- Más útiles en cámaras dedicadas

---

## 🔘 1.4 Flats (Imágenes de campo plano)

> Corrigen defectos ópticos.

### 🔹 ¿Corrigen?
- Viñeteo
- Polvo en el sensor
- Manchas del lente

### 🔹 Cómo se toman
- Misma configuración óptica
- Fondo uniforme (pantalla, cielo al amanecer)
- Imagen clara pero no saturada

### 🔹 ¿Para qué sirven?
- Hacen el fondo **homogéneo**
- Muy importantes para nebulosas

---

## 🧩 2. ¿Qué es el stacking?

**Stacking = combinar muchas imágenes del mismo tipo**

### 🔹 Idea fundamental
- La señal es constante
- El ruido es aleatorio

Al apilar:

- ✅ La señal **se suma**
- ❌ El ruido **se promedia**

---

## 📐 3. Fundamento matemático del stacking

Si se apilan $N$ imágenes:

### 🔹 Señal
$$
S_{\text{total}} = N \cdot S
$$

### 🔹 Ruido
$$
R_{\text{total}} \propto \frac{1}{\sqrt{N}}
$$

### 🔹 Relación señal-ruido (SNR)
$$
\text{SNR} \propto \sqrt{N}
$$

### 🔹 Ejemplos
| Número de fotos | Ruido relativo |
|---------------|---------------|
| 1 | 100% |
| 4 | 50% |
| 16 | 25% |
| 100 | 10% |

📌 **Duplicar calidad requiere cuadruplicar fotos**

---

## ⏱️ 4. Exposición larga vs ráfaga de fotos

### 🔹 Caso A: Una foto larga
Ejemplo:
- 1 × 60 s

**Ventajas**
- Mucha señal directa

**Desventajas**
- Más ruido térmico
- Riesgo alto
- Saturación de estrellas
- Seguimiento necesario

---

### 🔹 Caso B: Muchas fotos cortas (stacking)
Ejemplo:
- 60 × 1 s

**Ventajas**
- Menos ruido
- Menos riesgo
- Ideal sin montura
- Mejor control

**Desventaja**
- Requiere procesado

📌 **Resultado final suele ser superior**

---

## ⚖️ 5. Comparación resumida

| Aspecto | Foto larga | Muchas cortas + stacking |
|------|-----------|-------------------------|
| Ruido | Alto | Bajo |
| Riesgo | Alto | Bajo |
| Procesado | Simple | Más pasos |
| Calidad final | Variable | Mejor |

---

## 🎯 6. Flujo típico de trabajo

1. Captura de **lights**
2. Captura de **darks**
3. (Opcional) bias y flats
4. Stacking
5. Imagen lineal resultante
6. Procesado (histograma, color, etc.)

---

## ⚠️ 7. Imagen lineal vs no lineal

### 🔹 Imagen lineal
- Parece negra
- Contiene toda la información real
- No es agradable visualmente

### 🔹 Imagen no lineal
- Tras aplicar estirados (histograma, asinh)
- Visible al ojo humano
- Ya no es científicamente lineal

📌 Muchos procesos **solo funcionan en imagen lineal**

---

## 🧭 8. Regla de oro de la astrofotografía

> **No gana la mejor cámara,  
> gana quien acumula más tiempo total de luz.**

---

## 📝 Nota personal
Si el procesado no mejora la imagen:
- Falta señal
- Falta tiempo total
- O la imagen ya está bien

Forzar procesos **no crea información nueva**.
