# Simulaciones de Mecánica Estadística

Este repositorio es un espacio dedicado al desarrollo, análisis y visualización de simulaciones numéricas dentro del ámbito de la **Física Estadística** y la **Termodinámica Computacional**. El objetivo es construir una biblioteca modular de códigos educativos e interactivos para estudiar fenómenos colectivos y estocásticos en diferentes sistemas físicos.

## Estructura del Repositorio

El repositorio está organizado en carpetas independientes para cada modelo o fenómeno simulado, facilitando su exploración y escalabilidad:

*   **`01_Langevin_Dynamics/`** 
    *   Simulación de la ecuación diferencial estocástica (SDE) de Langevin mediante el algoritmo de Euler-Maruyama.
    *   Estudio del Desplazamiento Cuadrático Medio (DCM) y la transición del régimen inercial al difusivo.
    *   Análisis del teorema de fluctuación-disipación y relajación de velocidades.
*   *`02_Monte_Carlo_Ising/` (Próximamente)*
    *   Simulación del modelo de Ising en 2D para el estudio del ferromagnetismo y transiciones de fase críticas.
*   *`03_Molecular_Dynamics/` (Próximamente)*
    *   Simulación de dinámica molecular de gases ideales o fluidos de Lennard-Jones.

---

##  Simulaciones Destacadas

### 1. Dinámica de Langevin (Simulación Estocástica)
La primera simulación de esta colección modela el movimiento de partículas masivas inmersas en un baño térmico continuo. El sistema se rige por la ecuación diferencial estocástica:

M dV_t = -M\\gamma V_t dt + \\sqrt{2 M \\gamma k_B T} dW_t

#### Características principales:
*   **Ensamble de Partículas:** Simulación simultánea de hasta 12,000 trayectorias estocásticas usando operaciones vectorizadas en NumPy.
*   **Crossover Temporal:** Análisis visual logarítmico del paso del régimen balístico ($t^2$) al difusivo ($t$).
*   **Interactividad:** Formulario dinámico en Jupyter/Colab para explorar el impacto de la masa, la fricción y la temperatura del baño.

---

##  Requisitos del Sistema

Los proyectos están desarrollados en **Python 3** y diseñados para ejecutarse localmente o en la nube (Google Colab). Las dependencias científicas estándar requeridas incluyen:

*   `numpy` (Cálculo numérico optimizado)
*   `matplotlib` (Visualización científica y generación de gráficos vectoriales)

Instalación rápida:
```bash
pip install numpy matplotlib
Contribuciones y Aprendizaje
Este repositorio tiene un carácter educativo y de autoaprendizaje. Cada sección contiene:

Código fuente documentado paso a paso.
Discusión teórica y física detallada de los resultados.
Preguntas conceptuales y retos prácticos de programación para profundizar en los conceptos de manera autónoma.
¡Siéntete libre de clonar este repositorio, proponer mejoras o sugerir nuevas simulaciones abriendo un Issue o Pull Request!
