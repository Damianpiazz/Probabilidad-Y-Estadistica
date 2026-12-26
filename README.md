# 🎲 Probabilidad y Estadística

**De los axiomas de Kolmogórov a la recta de mínimos cuadrados: la cursada completa, resuelta y verificada.**

Notebooks de Jupyter con el desarrollo matemático, la verificación numérica y la resolución comentada de los ejercicios de las tres áreas de la materia — cada fórmula contrastada contra `scipy.stats` y cada resultado reproducible por Monte Carlo con semilla fija.

![Python](https://img.shields.io/badge/Python_3.13-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-4D77CF?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-F37626?logo=jupyter&logoColor=white)

---

## 📖 Resumen de la teoría

Toda la cursada sigue un mismo hilo: **modelar un fenómeno con probabilidad, estimar sus parámetros con datos, decidir sobre ellos con pruebas de hipótesis, y predecir con regresión.**

1. **Probabilidad clásica y conteo (01-probabilidad)** — todo arranca contando: espacios muestrales, variaciones y combinaciones, y el modelo de Laplace donde probabilidad es razón entre cardinales.
2. **Dependencia y Bayes (02-probabilidad)** — cuando los eventos se informan entre sí: probabilidad condicional, independencia (que NO es exclusión mutua), probabilidad total y el teorema de Bayes sobre particiones.
3. **Variables aleatorias (03-probabilidad)** — la función que asigna números a los resultados: función de probabilidad o densidad, acumulada, esperanza y varianza, y la cota universal de Chebyshev.
4. **Distribuciones (04 y 05-probabilidad)** — el repertorio completo: discretas (binomial, hipergeométrica, Poisson) y continuas (uniforme, normal), con sus condiciones de uso y cuándo una aproxima a otra (y cuándo deja de ser válido).
5. **Muestreo e inferencia puntual (01 y 02-estadistica)** — del dato a la estadística: distribuciones muestrales, teorema del límite central, y los criterios que hacen bueno a un estimador (sesgo, MSE, eficiencia, consistencia, máxima verosimilitud).
6. **Estimación por intervalos (03-estadistica)** — el estadístico pivote y los intervalos de confianza para medias y proporciones, con corrección por población finita y cálculo del tamaño de muestra.
7. **Pruebas de hipótesis (04 al 07-estadistica)** — decidir bajo incertidumbre: errores tipo I y II, potencia, valor p y la **dualidad intervalo–prueba**, evolucionando de la normal (varianza conocida) a chi-cuadrado y F (varianzas) y a la t de Student (varianza desconocida), hasta comparar dos poblaciones.
8. **Regresión lineal (01-regresion)** — predecir con datos bivariados: mínimos cuadrados, inferencia sobre la pendiente, tabla ANOVA con su prueba F (exactamente $F = t^2$), $R^2$, y los intervalos de confianza vs. predicción.

La regla de oro del repositorio: **ninguna fórmula se da por buena sin verificación numérica** — cuantiles tabulados a seis decimales contra `scipy.stats`, identidades exactas confirmadas a nivel de coma flotante (la descomposición $SCT = SCR + SCE$, $F = t^2$) y cobertura/potencia nominal reproducida por Monte Carlo.

---

## ✨ ¿Qué hay acá?

Tres tracks que se leen en orden. Cada notebook trae **marco teórico completo, ejercicios resueltos paso a paso con interpretación real de cada resultado, figuras y una sección de notas de validación**.

### 🎲 Track Probabilidad

| Notebook | Tema |
|---|---|
| `01-probabilidad.ipynb` | 🧮 Espacios muestrales, reglas de conteo y modelo clásico (Laplace) |
| `02-probabilidad.ipynb` | 🔀 Dependencia estadística, probabilidad condicional y teorema de Bayes |
| `03-probabilidad.ipynb` | 🎯 Variables aleatorias: densidad, momentos y teorema de Chebyshev |
| `04-probabilidad.ipynb` | 🎰 Distribuciones discretas: binomial, hipergeométrica y Poisson (+ aproximaciones) |
| `05-probabilidad.ipynb` | 📈 Distribuciones continuas: uniforme y normal (directa e inversa) |

### 📊 Track Estadística

| Notebook | Tema |
|---|---|
| `01-estadistica.ipynb` | 🏝️ Muestreo y teorema del límite central (corrección por finitud y por continuidad) |
| `02-estadistica.ipynb` | ⚖️ Estimación puntual: sesgo, MSE, eficiencia, consistencia y máxima verosimilitud |
| `03-estadistica.ipynb` | 📏 Estimación por intervalos: estadístico pivote, IC para media y proporción, tamaño de muestra |
| `04-estadistica.ipynb` | 🚨 Prueba de hipótesis: región de rechazo, errores tipo I/II, potencia y valor p |
| `05-estadistica.ipynb` | 🔭 Diferencia de dos poblaciones: dos medias y dos proporciones (con proporción agrupada) |
| `06-estadistica.ipynb` | 📦 Varianzas con chi-cuadrado y F de Fisher-Snedecor (razón de varianzas) |
| `07-estadistica.ipynb` | 🎓 Medias con t de Student: una muestra, t combinada (pooled) y pre-test F |

### 📉 Track Regresión

| Notebook | Tema |
|---|---|
| `01-regresion.ipynb` | 📐 Regresión lineal simple: mínimos cuadrados, ANOVA/F, $R^2$, IC e intervalos de predicción |

---

## 🔬 Cómo está construido cada notebook

1. **Marco teórico** — la definición, las fórmulas y los supuestos de cada modelo, con tabla de cuantiles de referencia contrastados contra `scipy.stats`.
2. **Ejercicios resueltos** — desarrollo matemático paso a paso, con la interpretación práctica de cada resultado ("¿qué significa realmente?").
3. **Verificación numérica** — normalización de distribuciones, suma de residuos ≈ 0, identidades exactas ($t^2 = F$, $SCT = SCR + SCE$) y cuadratura numérica para las integrales.
4. **Monte Carlo** — simulaciones con **semilla fija** que reproducen los valores teóricos: cobertura de los IC, tamaño real y potencia de las pruebas, convergencia a $1/\sqrt{M}$.
5. **Figuras** — densidades, regiones de rechazo, nubes de residuos, Q-Q plots y bandas de predicción, todas generadas en las propias celdas.

---

## 🚀 Puesta en marcha

Requisitos: **Python 3.11+** (el entorno verificado del repo usa 3.13).

```bash
# 1. Crear y activar el entorno virtual
python -m venv .venv
.venv\Scripts\Activate.ps1        # Windows (PowerShell)
# source .venv/bin/activate       # Linux / macOS

# 2. Instalar dependencias
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 3. Abrir JupyterLab y ejecutar cualquier notebook (Run All)
python -m jupyter lab
```

Para reejecutar un notebook completo y actualizar sus salidas almacenadas:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace 01-probabilidad.ipynb
```

Cada notebook es autocontenido y su ejecución secuencial reproduce todas las cifras y figuras. Los resultados son **determinísticos entre ejecuciones**: las simulaciones usan generadores con semilla fija.

---

## 📌 Convenciones

- **Verificación numérica**: ninguna fórmula se da por buena sin contrastarla contra `scipy.stats`; los cuantiles se tabulan a 6 decimales y las decisiones se toman con el valor completo.
- **Reproducibilidad**: dependencias fijadas por versión en `requirements.txt` (`numpy==2.4.4`, `scipy==1.17.1`, `matplotlib==3.10.9`, `jupyterlab==4.6.0`, `nbconvert==7.17.1`, `ipykernel==7.3.0`); Monte Carlo con semilla fija.
- **Dualidad**: cada prueba de hipótesis se contrasta con su intervalo de confianza — dicen lo mismo y deben coincidir en la conclusión.
- **Supuestos explícitos**: cada ejercicio declara los supuestos de su modelo (independencia, reposición, normalidad) y discute cuándo deja de cumplirlos.
- **Referencias**: Ross, Meyer y Walpole-Myers para probabilidad; Montgomery, Draper-Smith y Kutner para regresión.
