
# 🏭 Módulo 5: Gestión Integral de Inventarios MRO

Este módulo contiene el diseño de una política de inventario óptima para repuestos críticos de mantenimiento (MRO).

## 🎯 Objetivo de Negocio

Optimizar el capital de trabajo y garantizar la disponibilidad de repuestos críticos, minimizando el riesgo de parada de planta mediante técnicas avanzadas de clasificación y simulación.

## 🛠️ Stack Tecnológico

* **Lenguaje:** Python 3.x
* **Análisis:** Pandas, NumPy
* **Ciencia de Datos:** Scipy (Weibull), Simulación de Monte Carlo
* **Visualización:** Matplotlib, Seaborn

## 📈 Metodología Aplicada

1. **Criticidad (VED):** Evaluación multicriterio de impacto operativo.
2. **Clasificación ABC-XYZ:** Pareto económico y análisis de variabilidad.
3. **Demanda Intermitente (SBC):** Clasificación Syntetos-Boylan-Croston.
4. **TCO:** Análisis de costo total de propiedad por proveedor.
5. **Confiabilidad (Weibull):** Ajuste de curvas de falla.
6. **Optimización (Monte Carlo):** Simulación para hallar el stock óptimo $S$.

## 📂 Archivos

* `Gestion_Materiales_MRO.ipynb`: Notebook con el flujo analítico completo.
* `DataSet_MRO.xlsx`: Dataset con las hojas de maestro, técnico, consumo e historial de fallas.
