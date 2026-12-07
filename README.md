<div align="center">
  <img src="assets/banner.png" alt="Banner oficial RAIO - Research on Academic Interaction and Outcomes" width="100%" />

  <br/><br/>

  <p>
    <img src="assets/raio-app-logo.png" alt="Logo oficial RAIO" height="78" />
    &nbsp;&nbsp;&nbsp;&nbsp;
    <img src="assets/utea-logo.png" alt="Escudo de la Universidad Tecnológica de los Andes" height="78" />
  </p>

  <h1>RAIO — Research on Academic Interaction and Outcomes</h1>
  <p><strong>Aplicación móvil (Flutter) y consola web (PHP/MySQL) para analizar el uso de dispositivos móviles y el rendimiento académico en universitarios — UTEA, Cusco, 2026</strong></p>

  <p>
    <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-Android_%26_Web-06B6D4?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" /></a>
    <a href="docs/ARQUITECTURA_MOBILE_D.md"><img src="https://img.shields.io/badge/Backend-PHP_REST_%2B_MySQL-10B981?style=for-the-badge&logo=mysql&logoColor=white" alt="PHP y MySQL" /></a>
    <a href="docs/VALIDACION_INSTRUMENTOS.md"><img src="https://img.shields.io/badge/V_de_Aiken-0.981_(Aplicable)-059669?style=for-the-badge" alt="V de Aiken 0.981" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licencia-MIT-334155?style=for-the-badge" alt="Licencia MIT" /></a>
  </p>

  <img src="assets/raio-hero-banner.svg" alt="Indicadores metodológicos de RAIO" width="100%" />
</div>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Descripción del proyecto

**RAIO** (*Research on Academic Interaction and Outcomes*) es una herramienta de recolección de datos desarrollada con la metodología ágil **Mobile-D**. Permite analizar de forma seudonimizada y ética la relación entre el uso del teléfono inteligente durante las sesiones de clase y el rendimiento académico en estudiantes universitarios.

Este repositorio respalda el proyecto de investigación de pregrado:

> **«Aplicación móvil para analizar uso de dispositivos móviles y rendimiento académico en universitarios, Universidad Tecnológica de los Andes, Cusco, 2026»**

* **Autor:** Br. Vil Mijael Castro Muñoz ([ORCID: 0009-0000-4225-4429](https://orcid.org/0009-0000-4225-4429))
* **Asesora:** Dra. Jaqueline Huaman Vargas ([ORCID: 0000-0003-4691-9496](https://orcid.org/0000-0003-4691-9496))
* **Institución:** Universidad Tecnológica de los Andes (UTEA) — Facultad de Ingeniería, Escuela Profesional de Ingeniería de Sistemas e Informática, Filial Cusco, Perú (2026).
* **Línea de investigación:** Informática, sociedad y gestión del conocimiento.

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Diseño del estudio en síntesis

| Elemento | Detalle |
| :--- | :--- |
| **Población y muestra** | Estudiantes de la UTEA, Filial Cusco, semestre 2026-II (n = 344). Prueba piloto con n = 30. |
| **Variable 1: uso de dispositivos móviles** | Cuestionario de **12 ítems** en **4 dimensiones de 3 ítems** (uso académico en aula, uso no académico, dependencia del dispositivo, distracción y atención). Escala tipo Likert de 5 opciones: Nunca, Casi nunca, A veces, Casi siempre, Siempre. Se reporta un puntaje por dimensión. |
| **Variable 2: rendimiento académico** | Notas finales declaradas voluntariamente por el estudiante, con las que se calculan el PPS y la TAA. |
| **Etapas** | **Etapa 1:** cuestionario de uso del teléfono. **Etapa 2:** declaración de asignaturas, créditos y notas al cierre del semestre. Ambas se vinculan con el mismo código seudonimizado. |
| **Modalidades de respuesta** | Aplicación Android y versión web responsiva. |

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Interfaz de la aplicación móvil (Flutter)

### Capturas reales de la aplicación en dispositivo Android

<table>
  <tr>
    <td width="33.3%" align="center">
      <img src="assets/celular_1.png" alt="Pantalla de inicio y acceso a RAIO" width="100%" />
      <br/>
      <sub><strong>1. Acceso seudonimizado (RF1):</strong> ingreso con código asignado y PIN o credencial QR.</sub>
    </td>
    <td width="33.3%" align="center">
      <img src="assets/celular_2.png" alt="Cuestionario Likert de 12 ítems en RAIO" width="100%" />
      <br/>
      <sub><strong>2. Cuestionario digital (RF4):</strong> 12 ítems en 4 dimensiones (escala Likert 1–5).</sub>
    </td>
    <td width="33.3%" align="center">
      <img src="assets/celular_3.png" alt="Resultados por dimensión y ficha académica PPS/TAA" width="100%" />
      <br/>
      <sub><strong>3. Resultados y notas (RF7–RF8):</strong> perfil por dimensión y cálculo de PPS y TAA.</sub>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Arquitectura del sistema y modelo de datos

<div align="center">
  <img src="assets/raio-arquitectura.svg" alt="Arquitectura cliente-servidor de RAIO" width="100%" />
</div>

Flujo general: la aplicación (Android o web) envía las respuestas por HTTPS a una API REST en PHP, que las guarda en MySQL con el código seudonimizado del participante. La consola web de administración lee esa misma base de datos.

### Cálculo del rendimiento académico (Instrumento 2)

A partir de las calificaciones finales declaradas voluntariamente por cada estudiante (escala vigesimal entera de $0$ a $20$, nota aprobatoria $\ge 11$, sin acceso directo al sistema académico institucional):

* **Promedio Ponderado Semestral (PPS):** $\text{PPS} = \frac{\sum (N_i \times C_i)}{\sum C_i}$ ($0.00$ a $20.00$)
* **Tasa de Asignaturas Aprobadas (TAA):** $\text{TAA} = \left(\frac{A}{K}\right) \times 100$ ($0.00\%$ a $100.00\%$)

<details>
  <summary><strong>Ver diagrama entidad-relación (base de datos MySQL seudonimizada)</strong></summary>
  <br/>
  <div align="center">
    <img src="docs/diagramas/raio_er.png" alt="Diagrama entidad-relación de RAIO" width="90%" />
  </div>
</details>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Contexto institucional (UTEA Cusco)

<table>
  <tr>
    <td width="60%" align="center">
      <img src="assets/universidad.png" alt="Campus de la Universidad Tecnológica de los Andes, Filial Cusco" width="100%" />
      <br/>
      <sub><strong>Sede de estudio:</strong> Universidad Tecnológica de los Andes (UTEA), Filial Cusco — semestre 2026-II ($n = 344$ estudiantes).</sub>
    </td>
    <td width="40%" align="center">
      <img src="assets/qr.png" alt="Código QR de acceso rápido a RAIO" width="70%" />
      <br/>
      <sub><strong>Acceso QR (RF1):</strong> credencial rápida para participantes.</sub>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Validez y confiabilidad de los instrumentos

El instrumento de medición de la Variable 1 (*Uso de dispositivos móviles*, 12 ítems) fue sometido a **validación de contenido por juicio de tres expertos** mediante el coeficiente **V de Aiken** (Anexo 4 del proyecto de investigación), con un **índice global de $V = 0.981$** y dictamen **Aplicable**:

| Juez experto | Grado académico / filiación | Fecha de dictamen | Dictamen |
| :--- | :--- | :---: | :---: |
| **Dr. Ulises Sandro Quispe Gutierrez** | Doctor en Ciencias · Docente Principal, Universidad Nacional Micaela Bastidas de Apurímac | 21/11/2026 | Aplicable |
| **Mg. Javier Moreano Córdova** | Maestro en Docencia Universitaria · Docente EP Ingeniería de Sistemas, Universidad Andina del Cusco | 23/11/2026 | Aplicable |
| **Mg. Tula Anaya Bellido** | Maestro · Docente a tiempo completo, Universidad Tecnológica de los Andes | 02/12/2026 | Aplicable |

* **Consistencia interna y usabilidad (prueba piloto, $n = 30$):** evaluación por dimensión mediante **alfa de Cronbach** ($\alpha \ge 0.70$), **Escala de Usabilidad del Sistema (SUS)** validada al español (criterio $\ge 68$ puntos) y pruebas funcionales de caja negra bajo **ISO/IEC 25010:2023**.
* **Análisis estadístico (muestra definitiva, $n = 344$):** contraste bilateral mediante **rho de Spearman** ($\alpha = 0.05$) con ajuste de **Holm-Bonferroni** y correlación parcial en **IBM SPSS Statistics v. 26**.

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Ética, privacidad y permisos del sistema

RAIO cumple con la **Ley N.° 29733** (*Ley de Protección de Datos Personales del Perú*) y su Reglamento (**D.S. N.° 016-2024-JUS**):

* **Seudonimización estricta:** no se almacenan nombres, apellidos, DNI ni correos en la base de datos del aplicativo. La tabla de correspondencia se custodia cifrada (`AES-256`) fuera del servidor y se destruye al aprobarse el informe final.
* **Permisos mínimos y opcionales en Android:**
  * `INTERNET`: comunicación cifrada por **HTTPS** con la API REST.
  * `CAMERA` *(opcional)*: lectura rápida del código QR de acceso.
  * `PACKAGE_USAGE_STATS` *(estrictamente opcional)*: solo si el estudiante lo autoriza explícitamente, registra métricas agregadas de los últimos 7 días (promedio diario de pantalla, uso nocturno 22:00–06:00, desbloqueos y las 15 aplicaciones más usadas) **sin acceder jamás a mensajes, fotos, contactos ni ubicación**.

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Documentación del repositorio

| Documento | Contenido |
| :--- | :--- |
| [docs/01_informe_auditoria.md](docs/01_informe_auditoria.md) | Informe de auditoría |
| [docs/02_manual_instalacion.md](docs/02_manual_instalacion.md) | Manual de instalación |
| [docs/03_manual_administracion.md](docs/03_manual_administracion.md) | Manual de administración |
| [docs/04_manual_usuario_estudiante.md](docs/04_manual_usuario_estudiante.md) | Manual del usuario estudiante |
| [docs/05_documentacion_tecnica.md](docs/05_documentacion_tecnica.md) | Documentación técnica |
| [docs/06_api_rest.md](docs/06_api_rest.md) | API REST |
| [docs/07_trazabilidad_y_pruebas.md](docs/07_trazabilidad_y_pruebas.md) | Trazabilidad y pruebas |
| [docs/ARQUITECTURA_MOBILE_D.md](docs/ARQUITECTURA_MOBILE_D.md) | Arquitectura y metodología Mobile-D |
| [docs/VALIDACION_INSTRUMENTOS.md](docs/VALIDACION_INSTRUMENTOS.md) | Validación de instrumentos |
| [docs/PERMISOS_Y_PRIVACIDAD.md](docs/PERMISOS_Y_PRIVACIDAD.md) | Permisos y privacidad |

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Alcance actual y trabajo futuro

* **Alcance actual:** la aplicación se aplica en el semestre 2026-II a estudiantes de la UTEA, Filial Cusco, mediante instalación Android y versión web responsiva.
* **Trabajo futuro:** se considera publicar la aplicación en Google Play y App Store, y extenderla a otras escuelas profesionales o universidades, si se cuenta con el respaldo institucional necesario.

<p align="center"><img src="assets/divider.svg" alt="Separador" width="100%" /></p>

## Cómo citar este software

> Castro Muñoz, V. M. (2026). *RAIO: Aplicación móvil y consola web para analizar uso de dispositivos móviles y rendimiento académico en universitarios* [Software]. Universidad Tecnológica de los Andes, Cusco, Perú. https://github.com/mija450/RAIO-utea