# Arquitectura del Sistema y Metodología Mobile-D

## 1. Fases de Desarrollo (Mobile-D)

RAIO fue construido siguiendo las cinco iteraciones propuestas por Abrahamsson et al. (2004):

1. **Puesta en marcha:** Definición de arquitectura cliente-servidor (`Flutter` + `PHP REST API` + `MySQL`), estándares de seguridad y modelo relacional seudonimizado.
2. **Núcleo:** Implementación de autenticación por código y PIN (`RF1`), consentimiento informado con filtro de edad (`RF2`), pregunta filtro y variables de control (`RF3`), cuestionario Likert en cuatro secciones (`RF4`) y validación de envío único (`RF5`).
3. **Segundo núcleo:** Cálculo automático de puntajes dimensionales (`RF6`), retroalimentación con recomendaciones de autorregulación (`RF7`), ficha digital de declaración académica con cálculo automático de **PPS** y **TAA** (`RF8`), panel de monitoreo del investigador (`RF9`) y exportación codificada para SPSS/Excel (`RF10`).
4. **Estabilización:** Pruebas funcionales de caja negra bajo la norma **ISO/IEC 25010:2023** y ejecución de prueba piloto ($n = 30$).
5. **Cierre:** Liberación de **RAIO v1.0.0** (aplicación Android y versión web responsiva sobre HTTPS).

## 2. Fórmulas de Indicadores Académicos (Instrumento 2)

A partir de las calificaciones finales declaradas voluntariamente por cada participante (escala vigesimal entera de $0$ a $20$, nota aprobatoria $\ge 11$, excluyendo retiros formales):

* **Promedio Ponderado Semestral (PPS):**
  $$\text{PPS} = \frac{\sum_{i=1}^{K} (N_i \times C_i)}{\sum_{i=1}^{K} C_i} \in [0.00, 20.00]$$
* **Tasa de Asignaturas Aprobadas (TAA):**
  $$\text{TAA} = \left(\frac{A}{K}\right) \times 100 \in [0.00\%, 100.00\%]$$

Donde $N_i$ es la calificación final y $C_i$ los créditos de la asignatura $i$; $A$ es el total de asignaturas aprobadas y $K$ el total de asignaturas cursadas.
