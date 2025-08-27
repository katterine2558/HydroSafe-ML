# 💧 AquaGuard — Water Potability Classifier (DT & KNN)

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange)
![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-9cf)
![License](https://img.shields.io/badge/License-MIT-green)

> Clasificador **interpretable** de potabilidad del agua usando **Árbol de Decisión** y **K-Vecinos (KNN)**. Incluye EDA, limpieza, imputación, *pipelines* por modelo, búsqueda de hiperparámetros y evaluación con métricas de clasificación.

---

## ✨ TL;DR
- Dos modelos: **DecisionTreeClassifier** (con `class_weight='balanced'`) y **KNN** (requiere estandarización).
- EDA con conteo de *missing values* y chequeos de variables (pH, Sulfatos, Trihalometanos, Sólidos, Dureza, Conductividad, etc.).
- **GridSearchCV** para elegir imputación (media/mediana) y parámetros del modelo.
- Reportes de **matriz y métricas** (Exactitud, Precisión, Sensibilidad/Recall, F1) y **reglas** legibles desde el árbol.

---

## 🧠 ¿Qué hay aquí?
- **EDA**: sin duplicados; ~1.4k celdas con nulos. Se evalúan imputaciones y variables con baja relevancia (p.ej., Cloraminas, Conductividad, Trihalometanos).
- **Árbol de Decisión**: no requiere escalado; se usa `class_weight='balanced'` para el desbalance de clases.
- **KNN**: *pipeline* con imputación + **StandardScaler** + `KNeighborsClassifier`. Búsqueda de `n_neighbors=[1..5]`.
- **Interpretabilidad**: reglas basadas en **Sulfatos, pH, Sólidos, Dureza** (entre otras) que explican los cortes más predictivos.

---

## 📂 Estructura sugerida
```text
aquaguard/
├─ data/                      # dataset (no incluido)
├─ notebooks/
│  └─ PML-Proyecto-PT2_V1.ipynb
├─ reports/
│  └─ EDA_and_Models.html     # opcional
├─ src/
│  ├─ train_tree.py           # pipeline + gridsearch para Árbol
│  ├─ train_knn.py            # pipeline + gridsearch para KNN
│  └─ utils.py                # helpers (carga, métricas, plots)
├─ requirements.txt
└─ README.md
```

## ⚙️ Reproducir

Requisitos: Python 3.10+ y git.

> Requisitos: **Python 3.10+** y `git`. El dataset no está incluido.

1) **Clona el repo**
```bash
git clone https://github.com/<tu-usuario>/<tu-repo>.git
cd <tu-repo>
```
2) **Crea y activa un entorno virtual**
```bash
python -m venv .venv
source .venv/bin/activate
```
3) **Instala dependencias**
```bash
pip install -r requirements.txt
# Si no tienes requirements.txt, usa:
# pip install pandas scikit-learn matplotlib seaborn ydata-profiling
```
4) **Ubica el dataset**
``` bash
Coloca tu CSV en data/ (por ejemplo: data/water_potability.csv).
```
5) **Ejecuta el notebook**

```bash
python -m notebook
```

