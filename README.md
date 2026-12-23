# Probabilidad y Estadística

Repositorio de notebooks de Jupyter con la resolución computacional de ejercicios de probabilidad y estadística. Cada notebook combina el desarrollo matemático de los modelos, la verificación numérica con Python (`numpy`, `scipy`, `matplotlib`), la visualización de distribuciones, intervalos de confianza y regiones de rechazo, y la validación mediante simulación Monte Carlo con semilla fija.

## Notebooks

| Archivo | Tema central | Contenidos principales |
|---|---|---|
| `01-probabilidad.ipynb` | Probabilidad clásica | Espacios muestrales, clasificación del soporte, reglas de conteo, operaciones con eventos, conteo con y sin reposición |
| `01-estadistica.ipynb` | Muestreo y teorema del límite central | Distribución muestral de la media y de proporciones, factor de corrección por población finita, factor de corrección por continuidad, aproximación normal |
| `01-regresion.ipynb` | Regresión lineal simple | Mínimos cuadrados, error estándar de la estimación, inferencia sobre coeficientes, tabla ANOVA y prueba F, coeficiente de determinación, intervalos de confianza y de predicción |
| `02-probabilidad.ipynb` | Dependencia y teorema de Bayes | Probabilidad condicional, independencia estadística, probabilidad total, teorema de Bayes, diagramas de árbol, clasificación cruzada |
| `02-estadistica.ipynb` | Estimación puntual | Sesgo, varianza del estimador, error cuadrático medio, eficiencia relativa, consistencia, máxima verosimilitud en Poisson, binomial y normal |
| `03-probabilidad.ipynb` | Variables aleatorias | Función de probabilidad, densidad y función de acumulación, esperanza y varianza, teorema de Chebyshev |
| `03-estadistica.ipynb` | Estimación por intervalos | Estadístico pivote, intervalos para la media con varianza conocida y para una proporción, transformación lineal, corrección por población finita, tamaño de muestra |
| `04-probabilidad.ipynb` | Distribuciones discretas | Distribuciones binomial, hipergeométrica y de Poisson, condiciones de uso, relaciones de aproximación, aceptación de lotes |
| `04-estadistica.ipynb` | Prueba de hipótesis | Prueba para la media y para una proporción, región de rechazo, errores tipo I y tipo II, potencia, valor p, dualidad con el intervalo |
| `05-probabilidad.ipynb` | Distribuciones continuas | Distribución uniforme, distribución normal, estandarización, normal inversa, aproximaciones a la normal |
| `05-estadistica.ipynb` | Diferencia de dos poblaciones | Intervalo y prueba para la diferencia de medias, intervalo y prueba para la diferencia de proporciones, dualidad |
| `06-estadistica.ipynb` | Varianzas con chi-cuadrado y F | Intervalo y prueba para la varianza de una normal, distribución F de Fisher-Snedecor, intervalo y prueba para la razón de varianzas |
| `07-estadistica.ipynb` | Medias con t de Student | Intervalo y prueba para una media con varianza desconocida, varianza combinada y t combinada para dos poblaciones, pre-test F de igualdad de varianzas, verificación por simulación |
| `08-estadistica.ipynb` | Varianzas con chi-cuadrado y F | Intervalo y prueba para la varianza de una normal, distribución F de Fisher-Snedecor, con lectura de figuras y sección de verificación por simulación Monte Carlo |
| `09-estadistica.ipynb` | Medias con t de Student | Intervalo y prueba para una media con varianza desconocida, varianza combinada y t combinada para dos poblaciones, con lectura de figuras por sección |

## Requisitos previos

Python 3.11 o superior, con el ejecutable `python` disponible en el `PATH`. Las versiones fijadas de `numpy` y `scipy` requieren Python 3.11 como mínimo. El entorno verificado del repositorio utiliza Python 3.13.17.

Los comandos siguientes corresponden a PowerShell en Windows. En entornos POSIX, los ejecutables no llevan el sufijo `.ps1` y las rutas usan `/` como separador.

## Configuración del entorno virtual

Desde la raíz del repositorio:

```powershell
# Crear el entorno virtual
python -m venv .venv

# Activar el entorno
.\.venv\Scripts\Activate.ps1

# Actualizar pip e instalar dependencias
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Si la política de ejecución bloquea scripts de PowerShell, se habilita para la sesión actual antes de activar el entorno:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Las dependencias fijadas en `requirements.txt` son:

| Grupo | Paquetes |
|---|---|
| Cálculo numérico y gráficos | `numpy==2.4.4`, `scipy==1.17.1`, `matplotlib==3.10.9` |
| Ejecución de notebooks | `ipykernel==7.3.0`, `jupyterlab==4.6.0`, `nbconvert==7.17.1` |

## Ejecución de notebooks

### Jupyter Lab

```powershell
python -m jupyter lab
```

Se abre el explorador de archivos en el navegador. Seleccionar el kernel asociado al entorno `.venv` y ejecutar las celdas en orden.

### Ejecución por lotes con nbconvert

Para reejecutar un notebook completo y actualizar sus salidas almacenadas:

```powershell
python -m jupyter nbconvert --to notebook --execute --inplace 01-probabilidad.ipynb
```

Para ejecutar todos los notebooks del repositorio:

```powershell
Get-ChildItem -Filter *.ipynb | ForEach-Object {
    python -m jupyter nbconvert --to notebook --execute --inplace $_.FullName
}
```

El tiempo máximo de ejecución por celda se configura con `--ExecutePreprocessor.timeout`, expresado en segundos.

Para verificar que el kernel corresponde al entorno activo:

```powershell
python -m jupyter kernelspec list
```

## Estructura del repositorio

```
.
├── 01-probabilidad.ipynb     # Probabilidad clásica y reglas de conteo
├── 01-estadistica.ipynb      # Muestreo y teorema del límite central
├── 01-regresion.ipynb        # Regresión lineal simple
├── 02-probabilidad.ipynb     # Probabilidad condicional y teorema de Bayes
├── 02-estadistica.ipynb      # Estimación puntual
├── 03-probabilidad.ipynb     # Variables aleatorias y momentos
├── 03-estadistica.ipynb      # Estimación por intervalos
├── 04-probabilidad.ipynb     # Distribuciones discretas
├── 04-estadistica.ipynb      # Prueba de hipótesis para media y proporción
├── 05-probabilidad.ipynb     # Distribuciones continuas
├── 05-estadistica.ipynb      # Diferencia de dos medias y dos proporciones
├── 06-estadistica.ipynb      # Varianzas con chi-cuadrado y F
├── 07-estadistica.ipynb      # Medias con t de Student
├── 08-estadistica.ipynb      # Varianzas con chi-cuadrado y F, con lectura de figuras
├── 09-estadistica.ipynb      # Medias con t de Student, con lectura de figuras
├── requirements.txt          # Dependencias fijadas por versión
├── .gitignore                # Exclusiones de versionamiento
└── README.md                 # Este documento
```

## Notas de reproducibilidad

Las versiones de todas las dependencias están fijadas en `requirements.txt`. La instalación del manifiesto reproduce el entorno verificado; una actualización de paquetes puede alterar los últimos decimales de las salidas sin invalidar los desarrollos.

Los cálculos numéricos se realizan en precisión doble IEEE 754. Los cuantiles de las distribuciones de referencia se contrastan contra `scipy.stats` y se tabulan a seis decimales, de modo que los valores citados en el marco teórico coinciden con los impresos por cada notebook.

Las simulaciones Monte Carlo emplean generadores con semilla fija, por lo que los valores de cobertura, potencia y tamaño de prueba son determinísticos entre ejecuciones.

Las tablas y figuras se generan íntegramente en celdas de código. La ejecución secuencial del notebook reproduce todas las salidas.