<div align="center">
  <img src="assets/raio-hero-banner.svg" alt="RAIO - Research on Academic Interaction and Outcomes" width="100%" />

  <br/>

  [![Versión](https://img.shields.io/badge/Versión-1.0.0-2563EB?style=for-the-badge)](https://github.com/mija450/RAIO-utea/releases)
  [![Flutter](https://img.shields.io/badge/Flutter-Android_%26_Web-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
  [![PHP & MySQL](https://img.shields.io/badge/Backend-PHP_REST_%2B_MySQL-10B981?style=for-the-badge&logo=mysql&logoColor=white)](docs/ARQUITECTURA_MOBILE_D.md)
  [![V de Aiken](https://img.shields.io/badge/V_de_Aiken-0.981_(Aplicable)-059669?style=for-the-badge)](docs/VALIDACION_INSTRUMENTOS.md)
  [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-334155?style=for-the-badge)](LICENSE)
</div>

---

## Descripción del Proyecto

**RAIO** (*Research on Academic Interaction and Outcomes*) es una plataforma tecnológica desarrollada bajo la metodología ágil **Mobile-D** para analizar de forma rigurosa, seudonimizada y ética la relación entre los hábitos de uso de dispositivos móviles durante las sesiones de clase y el rendimiento académico en estudiantes universitarios.

Este repositorio respalda el proyecto de investigación de pregrado:
> **«Aplicación móvil para analizar uso de dispositivos móviles y rendimiento académico en universitarios, Universidad Tecnológica de los Andes, Cusco, 2026»**

* **Autor:** Br. Vil Mijael Castro Muñoz ([ORCID: 0009-0000-4225-4429](https://orcid.org/0009-0000-4225-4429))
* **Asesora:** Dra. Jaqueline Huaman Vargas ([ORCID: 0000-0003-4691-9496](https://orcid.org/0000-0003-4691-9496))
* **Institución:** Universidad Tecnológica de los Andes (UTEA) — Facultad de Ingeniería, Escuela Profesional de Ingeniería de Sistemas e Informática, Filial Cusco, Perú (2026).
* **Línea de investigación:** Informática, sociedad y gestión del conocimiento.

---

## Arquitectura del Sistema

<div align="center">
  <img src="assets/raio-arquitectura.svg" alt="Arquitectura cliente-servidor de RAIO" width="100%" />
</div>

### Componentes principales

1. **Aplicación Móvil y Versión Web del Estudiante (`Flutter / Dart`):**
   * Autenticación seudonimizada mediante código asignado (`PIL-001`–`PIL-030` en prueba piloto; `EST-001` en adelante en muestra definitiva) y PIN de 4 dígitos o escaneo de código QR.
   * **Consentimiento informado digital** obligatorio antes de iniciar, con filtro automático de mayoría de edad ($\ge 18$ años).
   * **Etapa 1 — Cuestionario sobre uso de dispositivos móviles:** 12 afirmaciones en escala Likert de 5 puntos (`1 = Nunca` a `5 = Siempre`), organizadas en 4 dimensiones (3 ítems cada una, puntaje de 3 a 15 por dimensión, sin puntaje global). Al finalizar, devuelve un perfil visual con recomendaciones de autorregulación digital sin bloquear el dispositivo.
   * **Etapa 2 — Ficha digital de declaración académica voluntaria:** El estudiante registra las asignaturas efectivamente cursadas en el semestre **2026-II**, sus créditos y calificaciones finales vigesimales ($0$ a $20$, aprobada $\ge 11$) consultadas en su portal estudiantil, sin acceso directo al ERP institucional.
2. **Servidor API REST y Base de Datos (`PHP + MySQL`):**
   * Validación estricta de rangos, integridad referencial y prevención de duplicados.
   * Cálculo automatizado y auditado de indicadores de rendimiento académico:
     * **Promedio Ponderado Semestral (PPS):** $	ext{PPS} = rac{\sum (N_i 	imes C_i)}{\sum C_i}$ ($0.00$ a $20.00$)
     * **Tasa de Asignaturas Aprobadas (TAA):** $	ext{TAA} = \left(rac{A}{K}ight) 	imes 100$ ($0.00\%$ a $100.00\%$)
3. **Consola Web de Investigación y Exportación Estadística:**
   * Monitoreo de avance de recolección, alertas de calidad, gestión de credenciales y exportación de matriz codificada compatible con **IBM SPSS Statistics v. 26** (contraste bilateral mediante *rho de Spearman* con ajuste de Holm-Bonferroni y correlación parcial).

---

## Validez y Confiabilidad de los Instrumentos

El instrumento de medición de la Variable 1 (*Uso de dispositivos móviles*, 12 ítems) fue sometido a **validación de contenido por juicio de tres expertos** mediante el coeficiente **V de Aiken** (Anexo 4 del proyecto de investigación), alcanzando un **índice global de $V = 0.981$** y dictamen **Aplicable**:

| Juez Experto | Grado Académico / Filiación | Fecha de Dictamen | Dictamen |
| :--- | :--- | :---: | :---: |
| **Dr. Ulises Sandro Quispe Gutierrez** | Doctor en Ciencias · Docente Principal, Universidad Nacional Micaela Bastidas de Apurímac | 21/11/2026 | Aplicable |
| **Mg. Javier Moreano Córdova** | Maestro en Docencia Universitaria · Docente EP Ingeniería de Sistemas, Universidad Andina del Cusco | 23/11/2026 | Aplicable |
| **Mg. Tula Anaya Bellido** | Maestro · Docente a tiempo completo, Universidad Tecnológica de los Andes | 02/12/2026 | Aplicable |

* **Consistencia interna y usabilidad (Prueba Piloto, $n = 30$):** Se evalúa por dimensión mediante el coeficiente **alfa de Cronbach** ($lpha \ge 0.70$) y la **Escala de Usabilidad del Sistema (SUS)** en su versión validada al español (criterio de aceptación $\ge 68$ puntos), además de pruebas funcionales de caja negra bajo **ISO/IEC 25010:2023**.
* **Muestra definitiva:** $n = 344$ estudiantes elegibles de pregrado de la Filial Cusco en el semestre **2026-II** (fórmula de Cochran para población finita $N pprox 3\,200$, $95\%$ de confianza, $e = 0.05$).

---

## Ética, Privacidad y Permisos del Sistema

RAIO cumple con la **Ley N.° 29733** (*Ley de Protección de Datos Personales del Perú*) y su Reglamento (**D.S. N.° 016-2024-JUS**):

* **Seudonimización estricta:** La base de datos del aplicativo **no almacena nombres, apellidos, DNI ni correos electrónicos**. La tabla de correspondencia se custodia cifrada (AES-256) fuera del servidor de recolección y se destruye al aprobarse el informe final.
* **Sin acceso a actas ni ERP institucional:** Las notas son declaradas voluntariamente por cada estudiante con su portal a la vista.
* **Permisos mínimos y opcionales en Android:**
  * `INTERNET`: Comunicación cifrada por **HTTPS** con el servidor.
  * `CAMERA` *(opcional)*: Lectura rápida del código QR de acceso.
  * `PACKAGE_USAGE_STATS` *(estrictamente opcional)*: Solo si el estudiante lo autoriza explícitamente en el consentimiento informado, registra métricas agregadas de los últimos 7 días (tiempo diario promedio, uso nocturno 22:00–06:00, número de desbloqueos y top 15 aplicaciones) para contrastar el autorreporte, **sin acceder jamás a mensajes, fotografías, contactos, ubicación ni contenidos personales**. Quien no otorgue este permiso participa en igualdad de condiciones.

Detalle completo en [docs/PERMISOS_Y_PRIVACIDAD.md](docs/PERMISOS_Y_PRIVACIDAD.md).

---

## Estructura del Repositorio

```text
RAIO-utea/
├── assets/
│   ├── raio-hero-banner.svg          # Banner principal animado de identidad RAIO
│   └── raio-arquitectura.svg         # Diagrama animado de flujo cliente-servidor
├── docs/
│   ├── ARQUITECTURA_MOBILE_D.md      # Fases Mobile-D, requisitos RF1–RF10 y modelo de datos
│   ├── VALIDACION_INSTRUMENTOS.md    # Consolidado V de Aiken (3 expertos), Cronbach y SUS
│   └── PERMISOS_Y_PRIVACIDAD.md      # Protocolo ético, Ley N.° 29733 y permisos Android
├── CITATION.cff                      # Metadatos oficiales de citación académica (APA / BibTeX)
├── LICENSE                           # Licencia MIT + atribución académica
└── README.md                         # Documentación principal del proyecto
```

---

## Cómo Citar este Software

Si utilizas o revisas este repositorio con fines académicos o de auditoría metodológica, puedes citarlo mediante el botón **"Cite this repository"** de GitHub (`CITATION.cff`) o en formato **APA 7.ª edición**:

> Castro Muñoz, V. M. (2026). *RAIO: Aplicación móvil y consola web para analizar uso de dispositivos móviles y rendimiento académico en universitarios (v1.0.0)* [Software]. Universidad Tecnológica de los Andes, Cusco, Perú. https://github.com/mija450/RAIO-utea
