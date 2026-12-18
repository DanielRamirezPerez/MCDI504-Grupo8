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

## Estructura del repositorio

```
MCDI504-Grupo8/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/data.csv                    # archivo original UCI, sin modificar (MD5 ee29c9ee9ea60654b5bb0a161c0a473d)
│   └── processed/particion_s1.csv      # entrenamiento / prueba por estudiante (fila original)
├── notebooks/
│   └── F1_Definicion.ipynb             # Fase 1 · Sumativa 1
├── outputs/
│   └── S1/                             # tablas exportadas por el notebook (anexos del informe)
└── docs/
    ├── figuras/S1/                     # figuras 1 a 5 del informe
    └── informe/S1/                     # MCDI504_S1_1_GRUPO8 (.docx y .pdf)
```

## Cómo reproducir

```bash
git clone https://github.com/DanielRamirezPerez/MCDI504-Grupo8.git
cd MCDI504-Grupo8
pip install -r requirements.txt
jupyter lab notebooks/F1_Definicion.ipynb     # Kernel > Restart & Run All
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
