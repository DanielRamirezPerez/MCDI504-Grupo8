# MCDI504-Grupo8 · Proyecto ABP

**Machine Learning I (MCDI504)**
Magíster en Ciencia de Datos e Inteligencia Artificial, Universidad Andrés Bello · 2026 · Docente: David Ruete Zúñiga

## Integrantes

- Abigail Robles Chávez
- Daniel Ramírez Pérez
- Matías Manríquez Ortiz
- Roberto Sánchez Saldivia

Repositorio: https://github.com/DanielRamirezPerez/MCDI504-Grupo8

## Problema

Alerta temprana de deserción en educación superior. Con el conjunto *Predict Students' Dropout and Academic Success*
(Realinho et al., 2021; UCI) se busca clasificar, al cierre del primer año académico, a cada estudiante como desertor
o titulado, para priorizar tutorías y apoyo.

- **Tipo de aprendizaje:** supervisado, clasificación binaria.
- **Variable objetivo:** `Deserta` = 1 (Dropout) frente a 0 (Graduate). Los 794 estudiantes Enrolled se excluyen porque
  su desenlace aún no se conoce.
- **Población de análisis:** 3.478 estudiantes, 38,6 % desertores (se excluyen además 152 registros sin actividad académica).
- **Variables excluidas por fuga de información:** `Tuition fees up to date` y `Debtor`.
- **Partición:** 70/30 estratificada, semilla 42, guardada por estudiante en `data/processed/particion_s1.csv`.

## Fase 2 · Regresión (Formativa 2)

- **Variable objetivo continua:** nota promedio del 2.º semestre (0-20), predicha con información disponible al cierre del 1.er semestre.
- **Población:** 2.828 estudiantes (se excluyen 650 con nota 0 = sin unidades aprobadas, todos desertores). Misma partición de la Fase 1.
- **Modelos:** regresión lineal simple, árbol de decisión y red neuronal (MLP), más un modelo ingenuo de referencia y validación cruzada de 5 pliegues.
- **Resultado en prueba (RMSE / R²):** lineal 1,152 / 0,245 · árbol 0,963 / 0,472 · red 0,960 / 0,475. Se elige el árbol como referencia (mismo desempeño, más interpretable).

## Estructura del repositorio

```
MCDI504-Grupo8/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/data.csv                    # archivo original UCI, sin modificar (MD5 ee29c9ee9ea60654b5bb0a161c0a473d)
│   └── processed/
│       ├── particion_s1.csv            # entrenamiento / prueba por estudiante (índice base 0 del archivo original)
│       └── poblacion_s2.csv            # población de regresión de la Fase 2
├── notebooks/
│   ├── F1_Definicion.ipynb             # Fase 1 · Sumativa 1
│   └── F2_Regresion.ipynb              # Fase 2 · Formativa 2
├── outputs/
│   ├── S1/                             # tablas de la Fase 1
│   └── S2/                             # métricas, ficha técnica y tablas de la Fase 2
└── docs/
    ├── figuras/S1/ y S2/               # figuras de cada informe
    └── informe/S1/ y S2/               # MCDI504_S1_1_GRUPO8 y MCDI504_S2_1_GRUPO8
```

## Cómo reproducir

```bash
git clone https://github.com/DanielRamirezPerez/MCDI504-Grupo8.git
cd MCDI504-Grupo8
pip install -r requirements.txt
jupyter lab notebooks/F1_Definicion.ipynb     # Kernel > Restart & Run All
jupyter lab notebooks/F2_Regresion.ipynb      # requiere data/processed/particion_s1.csv
```

El notebook usa rutas relativas a la raíz del repositorio y regenera las figuras de `docs/figuras/S1/`, las tablas de
`outputs/S1/` y la partición de `data/processed/`.

## Convención de commits

| Prefijo | Uso | Ejemplo |
| --- | --- | --- |
| `docs:` | Informes, README y documentación | `docs: agrega informe sumativa 1` |
| `data:` | Datos originales o procesados | `data: agrega particion de la fase 1` |
| `feat:` | Notebooks o análisis nuevos | `feat: agrega notebook F1_Definicion` |
| `fix:` | Correcciones de código o cifras | `fix: corrige ruta de figuras` |
| `test:` | Verificaciones de reproducibilidad | `test: verifica ejecucion completa del notebook` |

## Fuente de datos

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict students' dropout and academic success*
[Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89 (licencia CC BY 4.0).
