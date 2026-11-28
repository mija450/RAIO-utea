<div align="center">
  <img src="assets/banner_v2.png" alt="Banner Oficial RAIO - UTEA Filial Cusco" width="100%">
</div>

<br>

<div align="center">
  <table>
    <tr>
      <td align="center" width="120">
        <img src="assets/logo.png" alt="Logo RAIO" width="88">
      </td>
      <td align="center">
        <h1>RAIO — Research on Academic Interaction and Outcomes</h1>
        <p><strong>Sistema Multiplataforma para el Análisis del Uso de Dispositivos Móviles en el Aula Universitaria y su Relación con el Rendimiento Académico</strong></p>
        <p><sub>Universidad Tecnológica de los Andes (UTEA) — Filial Cusco • Escuela Profesional de Ingeniería de Sistemas e Informática • 2026-II</sub></p>
      </td>
      <td align="center" width="120">
        <img src="assets/utea.png" alt="Escudo UTEA" width="82">
      </td>
    </tr>
  </table>
</div>

<div align="center">

[![Descargar APK](https://img.shields.io/badge/DESCARGAR_APK-V1.0.0_(83.4_MB)-00C853?style=for-the-badge&logo=android&logoColor=white)](https://github.com/mija450/RAIO-utea/releases/latest)
[![Ver Releases](https://img.shields.io/badge/VER_LANZAMIENTO-RELEASES-2962FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mija450/RAIO-utea/releases)

![Versión](https://img.shields.io/badge/versión-v1.0.0-0284c7?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Android_8.0+-f97316?style=flat-square)
![Metodología](https://img.shields.io/badge/metodología-Mobile--D-8b5cf6?style=flat-square)
![Análisis](https://img.shields.io/badge/estadística-Spearman_%2B_Holm_%2B_SUS-0ea5e9?style=flat-square)
![Licencia](https://img.shields.io/badge/licencia-Académica_UTEA-6366f1?style=flat-square)
![Estado](https://img.shields.io/badge/estado-activo-10b981?style=flat-square)

<br>

[¿Qué es RAIO?](#-qué-es-raio) •
[Interfaz Móvil](#-interfaz-de-la-aplicación-móvil) •
[Dimensiones e Indicadores](#-dimensiones-e-indicadores-evaluados) •
[Rigor Metodológico](#-rigor-metodológico-y-arquitectura-de-tesis) •
[Descarga y QR](#-instalación-y-acceso-mediante-qr) •
[Privacidad y Citación](#-privacidad-ética-y-citación-académica)

</div>

---

## 🎯 ¿Qué es RAIO?

**RAIO** (*Research on Academic Interaction and Outcomes*) es una plataforma móvil y analítica diseñada para evaluar los patrones de uso de dispositivos móviles durante las sesiones académicas presenciales y su correlación con el rendimiento académico en estudiantes universitarios.

Articula una **aplicación móvil nativa en Flutter** con un **backend relacional en PHP y MySQL**, garantizando rigor psicométrico, anonimato por seudonimización y retroalimentación visual inmediata para el participante:

* **Acceso seudonimizado (`EST-XXX` + PIN):** Autenticación sin exposición de nombres, apellidos ni documentos de identidad, cumpliendo con los principios de confidencialidad ética en investigación universitaria.
* **Perfil diagnóstico inmediato:** Generación automática de gráfico de radar multidimensional, **Índice de Balance de Uso (`IBU`)**, mapa de calor **`4 × 3`** por ítem y distribución proporcional de tiempo en pantalla.
* **Usabilidad centrada en el estudiante (SUS):** Interfaz adaptable en modos **Claro**, **Gris** y **Oscuro** con transiciones fluidas a 60 Hz y recomendaciones personalizadas de autorregulación digital.

---

## 📱 Interfaz de la Aplicación Móvil

Flujo operativo de la aplicación compilada en **Flutter / Dart** para Android, desde la verificación inicial de entorno hasta la generación del perfil analítico del estudiante:

<div align="center">
  <table>
    <thead>
      <tr>
        <th align="center" width="33%">1. Identidad e Inicialización</th>
        <th align="center" width="33%">2. Acceso Seudonimizado (QR / PIN)</th>
        <th align="center" width="33%">3. Panel Analítico y Perfil IBU</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td align="center">
          <img src="assets/celular_1.png" alt="Pantalla de Inicio RAIO" width="230">
        </td>
        <td align="center">
          <img src="assets/celular_2.png" alt="Acceso de Participante RAIO" width="230">
        </td>
        <td align="center">
          <img src="assets/celular_3.png" alt="Panel Principal RAIO" width="230">
        </td>
      </tr>
      <tr>
        <td align="center">
          <sub>Arranque ligero, comprobación de integridad de sesión y sincronización segura con la API REST institucional.</sub>
        </td>
        <td align="center">
          <sub>Validación mediante código de participante (<code>EST-XXX</code>), escaneo QR en aula o PIN asignado por asignatura.</sub>
        </td>
        <td align="center">
          <sub>Captura del cuestionario Likert, registro voluntario de indicadores académicos, mapa de calor <code>4×3</code> y encuesta SUS.</sub>
        </td>
      </tr>
    </tbody>
  </table>
</div>

---

## 📊 Dimensiones e Indicadores Evaluados

El instrumento psicométrico consta de **12 ítems** organizados en **4 dimensiones** (3 ítems por dimensión en escala tipo Likert de 5 puntos, rango de `3` a `15` puntos por dimensión), complementados por el **Índice de Balance de Uso (`IBU`)** y dos indicadores objetivos de rendimiento académico semestral:

| Código | Variable / Dimensión | Rango / Escala | Interpretación Descriptiva y Operacional |
| :---: | :--- | :---: | :--- |
| **`AT`** | **Uso académico-técnico** | `3 – 15 pts` | Mide el aprovechamiento productivo del dispositivo móvil para apuntes digitales, consultas bibliográficas y herramientas de clase. |
| **`NA`** | **Uso no académico** | `3 – 15 pts` | Cuantifica la frecuencia de acceso a redes sociales, mensajería instantánea, streaming o entretenimiento durante la sesión lectiva. |
| **`IA`** | **Interrupción académica** | `3 – 15 pts` | Evalúa la pérdida de atención, fragmentación cognitiva y desvinculación de la explicación docente provocada por notificaciones o multitarea. |
| **`AR`** | **Autorregulación digital** | `3 – 15 pts` | Determina la capacidad del estudiante para gestionar tiempos, silenciar alertas y mantener hábitos conscientes de uso en el aula. |
| **`IBU`** | **Índice de Balance de Uso** | `Índice derivado` | Indicador compuesto que contrasta el uso orientado al aprendizaje (`AT` + `AR`) frente al uso distractor (`NA` + `IA`). |
| **`PPS`** | **Promedio Ponderado Semestral** | `0.00 – 20.00` | Indicador cuantitativo del rendimiento académico acumulado obtenido por el estudiante al cierre del semestre evaluado. |
| **`TAA`** | **Tasa de Asignaturas Aprobadas** | `0% – 100%` | Porcentaje de cursos aprobados respecto al total de asignaturas matriculadas en el periodo académico correspondiente. |
| **`SUS`** | **System Usability Scale** | `0 – 100 pts` | Escala estandarizada de 10 ítems que evalúa la facilidad de uso, eficiencia e idoneidad percibida de la aplicación móvil RAIO. |

---

## 🔬 Rigor Metodológico y Arquitectura de Tesis

### 1. Diseño de la Investigación
* **Tipo y Diseño:** Investigación aplicada y tecnológica con diseño no experimental, cuantitativo, correlacional y de corte transversal.
* **Población de Estudio:** Estudiantes matriculados en la **Escuela Profesional de Ingeniería de Sistemas e Informática** de la **Universidad Tecnológica de los Andes (UTEA), Filial Cusco** durante el semestre académico **2026-II** ($N \le 344$).
* **Procesamiento Estadístico:** Contrastación de normalidad, cálculo de coeficientes de correlación **Rho de Spearman ($\rho$)** con **corrección de Holm** para control de error Tipo I en comparaciones múltiples, y exportación directa de matrices codificadas hacia **IBM SPSS Statistics**.

### 2. Ingeniería de Software (Metodología Mobile-D)
El desarrollo de RAIO siguió las cinco fases de la metodología ágil **Mobile-D** (*Exploración, Inicialización, Producción, Estabilización y Pruebas del Sistema*):

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    ARQUITECTURA DEL SISTEMA RAIO v1.0                   │
├──────────────────────────────┬──────────────────────────────────────────┤
│   CLIENTE MÓVIL (ANDROID)    │      BACKEND & ANALÍTICA (SERVIDOR)      │
│   • Framework: Flutter/Dart  │      • API REST: PHP 8+ (JSON/HTTPS)     │
│   • UI: Temas Claro/Gris/Osc │      • Base de Datos: MySQL Relacional   │
│   • Visualización: Radar/4x3 │      • Dashboard Web: Monitoreo en vivo  │
│   • Validación: PIN / QR     │      • Exportación: CSV / IBM SPSS       │
└──────────────────────────────┴──────────────────────────────────────────┘
