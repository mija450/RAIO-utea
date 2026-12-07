<div align="center">
  <img src="assets/banner.png" alt="Banner Oficial RAIO - Research on Academic Interaction and Outcomes" width="100%" />

  <br/><br/>

  <p>
    <img src="assets/raio-app-logo.png" alt="Logo Oficial RAIO" height="78" />
        
    <img src="assets/utea-logo.png" alt="Escudo Universidad Tecnológica de los Andes" height="78" />
  </p>

  <h1>RAIO — Research on Academic Interaction and Outcomes</h1>
  <p><strong>Aplicación móvil (Flutter) y consola web (PHP/MySQL) para analizar el uso de dispositivos móviles y el rendimiento académico en universitarios — UTEA, Cusco, 2026</strong></p>

  <p>
    <a href="https://github.com/mija450/RAIO-utea/releases"><img src="https://img.shields.io/badge/Versión-1.0.0-0284C7?style=for-the-badge" alt="Versión 1.0.0" /></a>
    <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-Android_%26_Web-06B6D4?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" /></a>
    <a href="docs/ARQUITECTURA_MOBILE_D.md"><img src="https://img.shields.io/badge/Backend-PHP_REST_%2B_MySQL-10B981?style=for-the-badge&logo=mysql&logoColor=white" alt="PHP y MySQL" /></a>
    <a href="docs/VALIDACION_INSTRUMENTOS.md"><img src="https://img.shields.io/badge/V_de_Aiken-0.981_(Aplicable)-059669?style=for-the-badge" alt="V de Aiken 0.981" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licencia-MIT-334155?style=for-the-badge" alt="Licencia MIT" /></a>
  </p>

  <img src="assets/raio-hero-banner.svg" alt="Indicadores metodológicos RAIO v1.0.0" width="100%" />
</div>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Descripción del Proyecto

**RAIO** (*Research on Academic Interaction and Outcomes*) es una plataforma tecnológica desarrollada bajo la metodología ágil **Mobile-D** para analizar de forma rigurosa, seudonimizada y ética la relación entre los hábitos de uso de dispositivos móviles durante las sesiones de clase y el rendimiento académico en estudiantes universitarios.

Este repositorio respalda el proyecto de investigación de pregrado:
> **«Aplicación móvil para analizar uso de dispositivos móviles y rendimiento académico en universitarios, Universidad Tecnológica de los Andes, Cusco, 2026»**

* **Autor:** Br. Vil Mijael Castro Muñoz ([ORCID: 0009-0000-4225-4429](https://orcid.org/0009-0000-4225-4429))
* **Asesora:** Dra. Jaqueline Huaman Vargas ([ORCID: 0000-0003-4691-9496](https://orcid.org/0000-0003-4691-9496))
* **Institución:** Universidad Tecnológica de los Andes (UTEA) — Facultad de Ingeniería, Escuela Profesional de Ingeniería de Sistemas e Informática, Filial Cusco, Perú (2026).
* **Línea de investigación:** Informática, sociedad y gestión del conocimiento.

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Interfaz de la Aplicación Móvil (Flutter)

### Vista general del flujo estudiantil (Esquema vectorial)

<div align="center">
  <img src="assets/raio-pantallas-movil.svg" alt="Pantallas dibujadas de la aplicación móvil RAIO en Flutter" width="100%" />
</div>

### Capturas reales de la aplicación en dispositivo Android

<table>
  <tr>
    <td width="33.3%" align="center">
      <img src="assets/celular_1.png" alt="Pantalla de inicio y acceso RAIO" width="100%" />
      <br/>
      <sub><strong>1. Acceso seudonimizado (`RF1`):</strong> Ingreso con código asignado y PIN o credencial QR.</sub>
    </td>
    <td width="33.3%" align="center">
      <img src="assets/celular_2.png" alt="Cuestionario Likert de 12 ítems en RAIO" width="100%" />
      <br/>
      <sub><strong>2. Cuestionario digital (`RF4`):</strong> 12 ítems en 4 dimensiones (escala Likert 1–5).</sub>
    </td>
    <td width="33.3%" align="center">
      <img src="assets/celular_3.png" alt="Resultados dimensionales y ficha académica PPS/TAA" width="100%" />
      <br/>
      <sub><strong>3. Resultados y notas (`RF7`–`RF8`):</strong> Perfil dimensional y cálculo de PPS y TAA.</sub>
    </td>
  </tr>
</table>

<div align="center">
  <p>
    <img src="assets/badge-google-play.png" alt="Disponible para Android (APK / Google Play)" height="46" />
      
    <img src="assets/badge-app-store.png" alt="Versión Web Responsiva" height="46" />
  </p>
</div>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Arquitectura del Sistema y Modelo de Datos

<div align="center">
  <img src="assets/raio-arquitectura.svg" alt="Arquitectura cliente-servidor de RAIO" width="100%" />
</div>

### Cálculo Automatizado de Rendimiento Académico (Instrumento 2)

A partir de las calificaciones finales declaradas voluntariamente por cada estudiante (escala vigesimal entera de $0$ a $20$, nota aprobatoria $\ge 11$, sin acceso directo al ERP institucional):

* **Promedio Ponderado Semestral (PPS):** $\text{PPS} = \frac{\sum (N_i \times C_i)}{\sum C_i}$ ($0.00$ a $20.00$)
* **Tasa de Asignaturas Aprobadas (TAA):** $\text{TAA} = \left(\frac{A}{K}\right) \times 100$ ($0.00\%$ a $100.00\%$)

<details>
  <summary><strong>Ver Diagrama Entidad-Relación (Base de Datos MySQL Seudonimizada)</strong></summary>
  <br/>
  <div align="center">
    <img src="docs/diagramas/raio_er.png" alt="Diagrama Entidad-Relación de RAIO" width="90%" />
  </div>
</details>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Contexto Institucional e Identidad Visual (UTEA Cusco)

<table>
  <tr>
    <td width="40%" align="center">
      <img src="assets/universidad.png" alt="Campus Universidad Tecnológica de los Andes - Filial Cusco" width="100%" />
      <br/>
      <sub><strong>Sede de estudio:</strong> Universidad Tecnológica de los Andes (UTEA), Filial Cusco — Semestre 2026-II ($n = 344$ estudiantes).</sub>
    </td>
    <td width="36%" align="center">
      <img src="assets/Rai_mascota.png" alt="Rai - Mascota oficial de RAIO" width="100%" />
      <br/>
      <sub><strong>Rai (Asistente visual):</strong> Acompaña el cuestionario y la guía de autorregulación digital.</sub>
    </td>
    <td width="24%" align="center">
      <img src="assets/qr.png" alt="Código QR de acceso rápido a RAIO" width="85%" />
      <br/>
      <sub><strong>Acceso QR (`RF1`):</strong> Credencial rápida para participantes.</sub>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Validez y Confiabilidad de los Instrumentos

El instrumento de medición de la Variable 1 (*Uso de dispositivos móviles*, 12 ítems) fue sometido a **validación de contenido por juicio de tres expertos** mediante el coeficiente **V de Aiken** (Anexo 4 del proyecto de investigación), alcanzando un **índice global de $V = 0.981$** y dictamen **Aplicable**:

| Juez Experto | Grado Académico / Filiación | Fecha de Dictamen | Dictamen |
| :--- | :--- | :---: | :---: |
| **Dr. Ulises Sandro Quispe Gutierrez** | Doctor en Ciencias · Docente Principal, Universidad Nacional Micaela Bastidas de Apurímac | 21/11/2026 | Aplicable |
| **Mg. Javier Moreano Córdova** | Maestro en Docencia Universitaria · Docente EP Ingeniería de Sistemas, Universidad Andina del Cusco | 23/11/2026 | Aplicable |
| **Mg. Tula Anaya Bellido** | Maestro · Docente a tiempo completo, Universidad Tecnológica de los Andes | 02/12/2026 | Aplicable |

* **Consistencia interna y usabilidad (Prueba Piloto, $n = 30$):** Evaluación por dimensión mediante **alfa de Cronbach** ($\alpha \ge 0.70$), **Escala de Usabilidad del Sistema (SUS)** validada al español (criterio $\ge 68$ puntos) y pruebas funcionales de caja negra bajo **ISO/IEC 25010:2023**.
* **Análisis estadístico (Muestra definitiva, $n = 344$):** Contraste bilateral mediante **rho de Spearman** ($\alpha = 0.05$) con ajuste de **Holm-Bonferroni** y correlación parcial en **IBM SPSS Statistics v. 26**.

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Ética, Privacidad y Permisos del Sistema

RAIO cumple con la **Ley N.° 29733** (*Ley de Protección de Datos Personales del Perú*) y su Reglamento (**D.S. N.° 016-2024-JUS**):

* **Seudonimización estricta:** No se almacenan nombres, apellidos, DNI ni correos en la base de datos del aplicativo. La tabla de correspondencia se custodia cifrada (`AES-256`) fuera del servidor y se destruye al aprobarse el informe final.
* **Permisos mínimos y opcionales en Android:**
  * `INTERNET`: Comunicación cifrada por **HTTPS** con la API REST.
  * `CAMERA` *(opcional)*: Lectura rápida del código QR de acceso.
  * `PACKAGE_USAGE_STATS` *(estrictamente opcional)*: Solo si el estudiante lo autoriza explícitamente, registra métricas agregadas de los últimos 7 días (promedio diario de pantalla, uso nocturno 22:00–06:00, desbloqueos y top 15 aplicaciones) **sin acceder jamás a mensajes, fotos, contactos ni ubicación**.

Detalle técnico y documental en [`docs/`](docs/):
* [docs/ARQUITECTURA_MOBILE_D.md](docs/ARQUITECTURA_MOBILE_D.md) · [docs/VALIDACION_INSTRUMENTOS.md](docs/VALIDACION_INSTRUMENTOS.md) · [docs/PERMISOS_Y_PRIVACIDAD.md](docs/PERMISOS_Y_PRIVACIDAD.md)
* [docs/05_documentacion_tecnica.md](docs/05_documentacion_tecnica.md) · [docs/06_api_rest.md](docs/06_api_rest.md) · [docs/07_trazabilidad_y_pruebas.md](docs/07_trazabilidad_y_pruebas.md)

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Cómo Citar este Software

> Castro Muñoz, V. M. (2026). *RAIO: Aplicación móvil y consola web para analizar uso de dispositivos móviles y rendimiento académico en universitarios (v1.0.0)* [Software]. Universidad Tecnológica de los Andes, Cusco, Perú. https://github.com/mija450/RAIO-utea