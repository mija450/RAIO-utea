<div align="center">
  <img src="assets/banner.png" alt="Banner Oficial RAIO - UTEA Filial Cusco" width="100%">
</div>

<div align="center">
  <h1>RAIO — Research on Academic Interaction and Outcomes</h1>
  <p><strong>Sistema multiplataforma para analizar el uso de dispositivos móviles en el aula universitaria y su relación con el rendimiento académico</strong></p>
  <p><sub>Universidad Tecnológica de los Andes (UTEA) — Filial Cusco • Escuela Profesional de Ingeniería de Sistemas e Informática • 2026-II</sub></p>

  <p>
    <a href="https://github.com/mija450/RAIO-utea/releases/latest">
      <img src="https://img.shields.io/badge/DESCARGAR_APK-V1.0.0_(83.4_MB)-00C853?style=for-the-badge&logo=android&logoColor=white" alt="Descargar APK">
    </a>
    <a href="https://github.com/mija450/RAIO-utea/releases">
      <img src="https://img.shields.io/badge/VER_LANZAMIENTO-RELEASES-2962FF?style=for-the-badge&logo=github&logoColor=white" alt="Ver Releases">
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/versión-v1.0.0-0284c7?style=flat-square" alt="Versión">
    <img src="https://img.shields.io/badge/plataforma-Android_8.0+-f97316?style=flat-square" alt="Plataforma">
    <img src="https://img.shields.io/badge/metodología-Mobile--D-8b5cf6?style=flat-square" alt="Metodología">
    <img src="https://img.shields.io/badge/estadística-Spearman_%2B_Holm_%2B_SUS-0ea5e9?style=flat-square" alt="Estadística">
    <img src="https://img.shields.io/badge/estado-activo-10b981?style=flat-square" alt="Estado">
  </p>

  <p>
    <a href="#-qué-es-raio">¿Qué es RAIO?</a> •
    <a href="#-vista-de-la-aplicación-móvil">Vista de la App</a> •
    <a href="#-dimensiones-e-indicadores">Dimensiones</a> •
    <a href="#-metodología-de-tesis">Metodología</a> •
    <a href="#-descarga-y-acceso-qr">Descarga y QR</a>
  </p>
</div>

---

## 🎯 ¿Qué es RAIO?

**RAIO** (*Research on Academic Interaction and Outcomes*) convierte los hábitos de uso del celular durante las sesiones de clase en un perfil diagnóstico inmediato, claro y seudonimizado. Está compuesto por una **aplicación móvil nativa en Flutter** conectada a un **backend analítico en PHP y MySQL** para la recolección y procesamiento estadístico de datos universitarios.

* **Acceso seudonimizado (`EST-XXX` + PIN):** Protege la identidad del estudiante sin solicitar nombres, correos ni documentos personales.
* **Perfil visual inmediato:** Genera un gráfico de radar multidimensional, el **Índice de Balance de Uso (`IBU`)**, un mapa de calor **`4 × 3`** por ítem y la distribución proporcional de tiempo en pantalla.
* **Interfaz adaptable y fluida:** Diseño limpio en modos **Claro**, **Gris** y **Oscuro** con recomendaciones personalizadas de autorregulación digital.

---

## 📱 Vista de la Aplicación Móvil

<p align="center">
  <img src="assets/celular_1.png" alt="Pantalla Inicial RAIO" width="245">
     
  <img src="assets/celular_2.png" alt="Acceso de Participante RAIO" width="245">
     
  <img src="assets/celular_3.png" alt="Panel Analítico RAIO" width="245">
</p>

<p align="center">
  <sub><strong>1. Inicio y verificación</strong>  •  <strong>2. Acceso anónimo (QR / PIN)</strong>  •  <strong>3. Cuestionario, perfil IBU y encuesta SUS</strong></sub>
</p>

---

## 📊 Dimensiones e Indicadores

El instrumento evalúa **4 dimensiones psicométricas** (12 ítems en escala Likert de `3` a `15` puntos por dimensión), junto con el balance de uso, el rendimiento académico semestral y la usabilidad del software:

| Código | Dimensión / Indicador | Escala | Descripción Operacional |
| :---: | :--- | :---: | :--- |
| **`AT`** | **Uso académico-técnico** | `3 – 15 pts` | Aprovechamiento productivo del móvil para apuntes, consultas y herramientas de clase. |
| **`NA`** | **Uso no académico** | `3 – 15 pts` | Frecuencia de uso de redes sociales, mensajería o entretenimiento durante la sesión lectiva. |
| **`IA`** | **Interrupción académica** | `3 – 15 pts` | Fragmentación de la atención y distracción provocada por notificaciones o multitarea. |
| **`AR`** | **Autorregulación digital** | `3 – 15 pts` | Capacidad del estudiante para gestionar tiempos, silenciar alertas y controlar su uso en aula. |
| **`IBU`** | **Índice de Balance de Uso** | `Derivado` | Contrasta las conductas orientadas al aprendizaje (`AT` + `AR`) frente a las distractoras (`NA` + `IA`). |
| **`PPS`** | **Promedio Ponderado Semestral** | `0.00 – 20.00` | Rendimiento académico acumulado obtenido por el estudiante al cierre del semestre. |
| **`TAA`** | **Tasa de Asignaturas Aprobadas** | `0% – 100%` | Porcentaje de asignaturas aprobadas respecto al total matriculado en el periodo. |
| **`SUS`** | **System Usability Scale** | `0 – 100 pts` | Evaluación estandarizada de facilidad de uso, eficiencia e idoneidad percibida de la app. |

---

## 🔬 Metodología de Tesis

* **Diseño e Instrumentación:** Estudio cuantitativo, no experimental, correlacional y de corte transversal aplicado en la **Escuela Profesional de Ingeniería de Sistemas e Informática (UTEA, Filial Cusco)** durante el semestre **2026-II** ($N \le 344$).
* **Análisis Estadístico:** Correlación no paramétrica **Rho de Spearman ($\rho$)** con **corrección de Holm** para comparaciones múltiples y exportación directa hacia **IBM SPSS Statistics**.
* **Arquitectura de Software:** Desarrollada bajo la metodología ágil **Mobile-D**, integrando cliente **Flutter / Dart**, API REST en **PHP 8+**, base de datos **MySQL** y panel web de monitoreo.

---

## 📥 Descarga y Acceso QR

<div align="center">
  <img src="assets/qr.png" alt="Código QR Oficial RAIO" width="165"><br>
  <sub><strong>Escanea el código QR o descarga el instalador oficial</strong></sub>
</div>

1. Descarga **`app-release.apk`** desde [Releases v1.0.0](https://github.com/mija450/RAIO-utea/releases/latest) o escaneando el código QR.
2. Instala el archivo en tu dispositivo **Android 8.0 o superior** (habilitando *Permitir desde esta fuente* si el sistema lo solicita).
3. Ingresa con tu código seudonimizado (`EST-XXX`) y el **PIN único** asignado en aula.

---

## 📚 Citación Académica (APA 7.ª ed.)

```text
Castro Muñoz, V. M. (2026). RAIO: Research on Academic Interaction and Outcomes (Versión 1.0.0) [Software móvil]. Escuela Profesional de Ingeniería de Sistemas e Informática, Universidad Tecnológica de los Andes (UTEA), Filial Cusco. [https://github.com/mija450/RAIO-utea](https://github.com/mija450/RAIO-utea)
