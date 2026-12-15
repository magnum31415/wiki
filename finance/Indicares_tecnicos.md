---
title: Indicadores técnicos — SMA, RSI, OBV y MACD
tags: [inversiones, analisis-tecnico, bolsa]
---

# Indicadores técnicos: SMA(200), SMA(500), RSI, OBV y MACD

Guía de referencia para interpretar tendencias, volumen, momentum y posibles cambios de dirección. Los diagramas son esquemáticos y los ejemplos numéricos son hipotéticos, salvo el apartado de LVMH.

## 1. SMA(200) y SMA(500) — Simple Moving Average

La media móvil simple calcula la media aritmética de los últimos N cierres. Suaviza el ruido del precio y ayuda a identificar la tendencia.

**Fórmula:** `SMA(N) = suma de los últimos N cierres / N`.

Ejemplo: si los cinco últimos cierres son 100, 102, 98, 104 y 106 €, la SMA(5) es 102 €.

| Media | Gráfico diario (1D) | Gráfico semanal (1W) |
|---|---|---|
| SMA(200) | 200 sesiones (~10 meses) | 200 semanas (~4 años) |
| SMA(500) | 500 sesiones (~2 años) | 500 semanas (~10 años) |

La SMA(200) reacciona más rápido que la SMA(500). La segunda ofrece una perspectiva más lenta y estructural. Se necesitan suficientes datos históricos para calcularlas.

| Observación | Interpretación |
|---|---|
| Precio por encima de ambas medias ascendentes | Tendencia de fondo favorable |
| Precio por debajo de ambas medias descendentes | Tendencia de fondo desfavorable |
| SMA200 cruza por encima de SMA500 | Posible mejora estructural, con retraso |
| SMA200 cruza por debajo de SMA500 | Posible deterioro estructural, con retraso |
| Medias planas y precio cruzándolas repetidamente | Posible lateralidad |

```mermaid
flowchart LR
    A[Precio por encima de las medias] --> B{Pendiente de las medias}
    B -->|Ascendente| C[Tendencia alcista respaldada]
    B -->|Descendente| D[Posible rebote en tendencia bajista]
    B -->|Plana| E[Posible transición o lateralidad]
```

```text
Ejemplo alcista (esquemático)
Precio ↑                         /\/ Precio
       |                   /\/--/
       |           _______/------ SMA200
       |    ______/______________ SMA500
       +------------------------→ Tiempo
```

Las medias pueden actuar como zonas de soporte o resistencia dinámica, pero no garantizan rebotes. Un precio muy por debajo de las medias no implica infravaloración fundamental. Los cruces son señales retrasadas; el nombre clásico «golden cross» suele referirse a SMA50/SMA200, no a SMA200/SMA500.

## 2. RSI(14) — Relative Strength Index

Mide la intensidad relativa de las subidas y bajadas recientes del precio. Oscila entre 0 y 100. La configuración habitual es 14 períodos.

**Fórmula:** `RSI = 100 - 100 / (1 + RS)`, donde RS es la media suavizada de ganancias dividida por la media suavizada de pérdidas (en magnitud), habitualmente con el método de Wilder.

| RSI | Interpretación |
|---|---|
| > 70 | Sobrecompra |
| 50–70 | Predominio alcista |
| 30–50 | Predominio bajista |
| < 30 | Sobreventa |

```text
100 ────────────────────────────
 70 ───── Sobrecompra ──────────
             /\
 50 ────────/──\─────────────── Neutral
                 \       /\
 30 ──────────────\─/\──/──\─── Sobreventa
                    \/
  0 ────────────────────────────
                          Tiempo →
```

### Divergencias regulares

Comparar dos mínimos o máximos relevantes del precio con los valores del RSI en esos mismos momentos.

| Tipo | Precio | RSI | Interpretación |
|---|---|---|---|
| Alcista | Mínimo 100 → 90 € | Mínimo 25 → 35 | La caída pierde impulso relativo |
| Bajista | Máximo 100 → 110 € | Máximo 80 → 65 | La subida pierde impulso relativo |

```text
Divergencia alcista             Divergencia bajista
Precio:   100 ↘ 90              Precio: 100 ↗ 110
RSI:       25 ↗ 35              RSI:     80 ↘ 65
           mínimos                         máximos
```

La sobreventa no equivale a una señal de compra, ni la sobrecompra a una de venta. Una divergencia puede fallar; conviene esperar a que los extremos se consoliden y observar la estructura del precio.

## 3. OBV — On Balance Volume

Indicador acumulativo que asigna el volumen de cada período al sentido del cambio del cierre respecto al anterior.

- Si el cierre sube: `OBV = OBV anterior + volumen`.
- Si el cierre baja: `OBV = OBV anterior - volumen`.
- Si el cierre no cambia: el OBV permanece igual.

| Sesión | Cierre | Volumen | OBV |
|---|---:|---:|---:|
| Lunes | 100 € | — | 0 |
| Martes | 103 € | 5.000 | 5.000 |
| Miércoles | 105 € | 8.000 | 13.000 |
| Jueves | 102 € | 3.000 | 10.000 |
| Viernes | 106 € | 7.000 | 17.000 |

El nivel absoluto depende del punto de inicio; importa la pendiente y los máximos y mínimos relativos. Un OBV negativo no es por sí solo bajista.

| Precio | OBV | Interpretación |
|---|---|---|
| Sube | Sube | Volumen confirma la subida |
| Baja | Baja | Volumen confirma la caída; posible distribución |
| Lateral | Sube | Posible acumulación |
| Lateral | Baja | Posible distribución |
| Mínimos decrecientes | Mínimos crecientes | Divergencia alcista |
| Máximos crecientes | Máximos decrecientes | Divergencia bajista |

```text
Acumulación posible             Distribución posible
Precio:  ──/\──/\──             Precio: ──/\──/\──
OBV:     __/──/──↗              OBV:    ──\__\__↘
```

```mermaid
flowchart TD
    A[Comparar precio y OBV] --> B{Confirman la misma dirección?}
    B -->|Sí| C[Volumen respalda la tendencia]
    B -->|No| D[Buscar divergencia o lateralidad]
    D --> E[Esperar confirmación en el precio]
```

**Acumulación** y **distribución** son interpretaciones, no pruebas de compras o ventas institucionales. Cada operación tiene comprador y vendedor; el OBV no distingue órdenes agresoras ni mide flujo neto de capital. Un pico de volumen aislado puede distorsionarlo.

## 4. MACD(12,26,9) — Moving Average Convergence Divergence

Indicador de tendencia y momentum basado en medias móviles exponenciales (EMA), que conceden mayor peso a los datos recientes.

| Componente | Cálculo |
|---|---|
| Línea MACD | EMA(12) − EMA(26) |
| Línea de señal | EMA(9) de la línea MACD |
| Histograma | MACD − señal |

Ejemplo: EMA12 = 96 €, EMA26 = 100 €, señal = −5 €. El MACD es −4 € y el histograma es +1 €. Hay mejora relativa del impulso, aunque la EMA rápida sigue por debajo de la lenta.

| Observación | Interpretación |
|---|---|
| MACD > 0 | EMA rápida por encima de la lenta |
| MACD < 0 | EMA rápida por debajo de la lenta |
| MACD cruza sobre la señal | Cruce alcista de momentum |
| MACD cruza bajo la señal | Cruce bajista de momentum |
| Histograma negativo acercándose a cero | Disminuye la distancia bajista entre las líneas |
| Histograma positivo alejándose de cero | Aumenta la distancia alcista entre las líneas |

```text
Ejemplo: cruce alcista por debajo de cero
Cero ───────────────────────────
MACD      \              /──────
           \            X
Señal       \__________/ ───────
             \________/

Histograma  -4  -3  -2  -1  +1  +2
                             ↑
                       Cruce alcista
```

Un cruce alcista bajo cero puede sugerir agotamiento bajista, pero no confirma una tendencia alcista. Un histograma verde decreciente indica pérdida de ventaja de la línea MACD respecto a la señal. Los colores exactos dependen de la plataforma: comprobar signo y evolución. MACD puede dar señales falsas en mercados laterales.

## 5. Interpretación conjunta: buscar un posible suelo

```mermaid
flowchart TD
    A[Precio en tendencia bajista] --> B{RSI muestra divergencia alcista?}
    B -->|Sí| C{OBV se estabiliza o mejora?}
    B -->|No| H[Sin señal suficiente: seguir observando]
    C -->|Sí| D{MACD mejora o cruza al alza?}
    C -->|No| H
    D -->|Sí| E[Posible formación de suelo]
    D -->|No| H
    E --> F{Precio forma mínimo creciente y supera resistencia local?}
    F -->|Sí| G[Mayor evidencia de cambio de tendencia]
    F -->|No| H
```

| Precio | RSI | OBV | MACD | Lectura conjunta |
|---|---|---|---|---|
| Baja | Baja | Baja | Bajista | Caída respaldada por indicadores |
| Baja | Mejora | Baja | Mejora | Posible agotamiento, sin confirmación por volumen |
| Lateral | Mejora | Sube | Cruce alcista | Posible formación de suelo |
| Sube | Sube | Sube | Alcista | Recuperación respaldada por indicadores |
| Sube | Baja | Baja | Pierde fuerza | Posible debilidad del rebote |

```text
Ejemplo de estructura de suelo (hipotética)
Precio
  | \                                 / 4. Ruptura del máximo local
  |  \         2. Rebote              /
  |   \       /\____________________/
  |    \     /  \                  /
  |     \___/    \________________/  3. Mínimo creciente
  |     1. Mínimo
  +------------------------------------→ Tiempo
```

No es obligatorio que todas las señales se cumplan ni existe una puntuación que garantice el éxito. RSI y MACD comparten información del precio y no son pruebas independientes. En velas diarias o semanales abiertas las señales son provisionales.

## 6. Ejemplo real: LVMH, captura del 15/12/2026

Datos leídos de las dos capturas de la conversación, no cotizaciones verificadas externamente. La sesión y la semana podían estar aún abiertas.

| Indicador | Diario | Semanal |
|---|---:|---:|
| Precio | 368,30 € | 368,45 € |
| SMA200 | 446,30 € | 627,47 € |
| SMA500 | 516,56 € | 517,36 € |
| RSI14 | 31,13 | 34,59 |
| OBV | −14,31 M | 391,48 M |
| MACD | −3,99 | −24,73 |
| Señal | −2,52 | −25,89 |
| Histograma | −1,47 | +1,16 |

- **SMA:** el precio está bajo ambas medias en las dos temporalidades.
- **RSI:** debilidad, cerca de sobreventa en diario. Una posible divergencia requiere confirmar mínimos comparables.
- **OBV:** descendente en ambas capturas; no confirma acumulación. Los valores absolutos diario/semanal no son directamente comparables.
- **MACD:** diario bajista respecto a su señal; semanal ligeramente por encima de su señal, pero bajo cero.
- **Conclusión técnica:** posible desaceleración de la caída en semanal, sin confirmación de suelo. El análisis técnico no determina si LVMH está infravalorada.

## 7. Chuleta rápida

| Indicador | Pregunta clave |
|---|---|
| SMA200 | ¿Cuál es la tendencia de fondo? |
| SMA500 | ¿Cuál es la tendencia estructural? |
| RSI | ¿Está ganando o perdiendo impulso el precio? |
| OBV | ¿El volumen confirma el movimiento? |
| MACD | ¿Está cambiando el momentum de la tendencia? |
| Precio | ¿Hay máximos y mínimos crecientes o decrecientes? |

Para inversión a largo plazo, complementar siempre la lectura técnica con valoración, beneficios, flujo de caja, deuda y sostenibilidad del dividendo. Esta guía es educativa y no constituye una recomendación de compra o venta.
