<div align="center">
  <img src="assets/raio-hero-banner.svg" alt="RAIO - Research on Academic Interaction and Outcomes" width="100%" />

  <br/>

  [![VersiÃ³n](https://img.shields.io/badge/VersiÃ³n-1.0.0-2563EB?style=for-the-badge)](https://github.com/mija450/RAIO-utea/releases)
  [![Flutter](https://img.shields.io/badge/Flutter-Android_%26_Web-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
  [![PHP & MySQL](https://img.shields.io/badge/Backend-PHP_REST_%2B_MySQL-10B981?style=for-the-badge&logo=mysql&logoColor=white)](docs/ARQUITECTURA_MOBILE_D.md)
  [![V de Aiken](https://img.shields.io/badge/V_de_Aiken-0.981_(Aplicable)-059669?style=for-the-badge)](docs/VALIDACION_INSTRUMENTOS.md)
  [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-334155?style=for-the-badge)](LICENSE)
</div>

---

## DescripciÃ³n del Proyecto

**RAIO** (*Research on Academic Interaction and Outcomes*) es una plataforma tecnolÃ³gica desarrollada bajo la metodologÃ­a Ã¡gil **Mobile-D** para analizar de forma rigurosa, seudonimizada y Ã©tica la relaciÃ³n entre los hÃ¡bitos de uso de dispositivos mÃ³viles durante las sesiones de clase y el rendimiento acadÃ©mico en estudiantes universitarios.

Este repositorio respalda el proyecto de investigaciÃ³n de pregrado:
> **Â«AplicaciÃ³n mÃ³vil para analizar uso de dispositivos mÃ³viles y rendimiento acadÃ©mico en universitarios, Universidad TecnolÃ³gica de los Andes, Cusco, 2026Â»**

* **Autor:** Br. Vil Mijael Castro MuÃ±oz ([ORCID: 0009-0000-4225-4429](https://orcid.org/0009-0000-4225-4429))
* **Asesora:** Dra. Jaqueline Huaman Vargas ([ORCID: 0000-0003-4691-9496](https://orcid.org/0000-0003-4691-9496))
* **InstituciÃ³n:** Universidad TecnolÃ³gica de los Andes (UTEA) â€” Facultad de IngenierÃ­a, Escuela Profesional de IngenierÃ­a de Sistemas e InformÃ¡tica, Filial Cusco, PerÃº (2026).
* **LÃ­nea de investigaciÃ³n:** InformÃ¡tica, sociedad y gestiÃ³n del conocimiento.

---

## Arquitectura del Sistema

<div align="center">
  <img src="assets/raio-arquitectura.svg" alt="Arquitectura cliente-servidor de RAIO" width="100%" />
</div>

### Componentes principales

1. **AplicaciÃ³n MÃ³vil y VersiÃ³n Web del Estudiante (`Flutter / Dart`):**
   * AutenticaciÃ³n seudonimizada mediante cÃ³digo asignado (`PIL-001`â€“`PIL-030` en prueba piloto; `EST-001` en adelante en muestra definitiva) y PIN de 4 dÃ­gitos o escaneo de cÃ³digo QR.
   * **Consentimiento informado digital** obligatorio antes de iniciar, con filtro automÃ¡tico de mayorÃ­a de edad ($\ge 18$ aÃ±os).
   * **Etapa 1 â€” Cuestionario sobre uso de dispositivos mÃ³viles:** 12 afirmaciones en escala Likert de 5 puntos (`1 = Nunca` a `5 = Siempre`), organizadas en 4 dimensiones (3 Ã­tems cada una, puntaje de 3 a 15 por dimensiÃ³n, sin puntaje global). Al finalizar, devuelve un perfil visual con recomendaciones de autorregulaciÃ³n digital sin bloquear el dispositivo.
   * **Etapa 2 â€” Ficha digital de declaraciÃ³n acadÃ©mica voluntaria:** El estudiante registra las asignaturas efectivamente cursadas en el semestre **2026-II**, sus crÃ©ditos y calificaciones finales vigesimales ($0$ a $20$, aprobada $\ge 11$) consultadas en su portal estudiantil, sin acceso directo al ERP institucional.
2. **Servidor API REST y Base de Datos (`PHP + MySQL`):**
   * ValidaciÃ³n estricta de rangos, integridad referencial y prevenciÃ³n de duplicados.
   * CÃ¡lculo automatizado y auditado de indicadores de rendimiento acadÃ©mico:
     * **Promedio Ponderado Semestral (PPS):** $	ext{PPS} = rac{\sum (N_i 	imes C_i)}{\sum C_i}$ ($0.00$ a $20.00$)
     * **Tasa de Asignaturas Aprobadas (TAA):** $	ext{TAA} = \left(rac{A}{K}ight) 	imes 100$ ($0.00\%$ a $100.00\%$)
3. **Consola Web de InvestigaciÃ³n y ExportaciÃ³n EstadÃ­stica:**
   * Monitoreo de avance de recolecciÃ³n, alertas de calidad, gestiÃ³n de credenciales y exportaciÃ³n de matriz codificada compatible con **IBM SPSS Statistics v. 26** (contraste bilateral mediante *rho de Spearman* con ajuste de Holm-Bonferroni y correlaciÃ³n parcial).

---

## Validez y Confiabilidad de los Instrumentos

El instrumento de mediciÃ³n de la Variable 1 (*Uso de dispositivos mÃ³viles*, 12 Ã­tems) fue sometido a **validaciÃ³n de contenido por juicio de tres expertos** mediante el coeficiente **V de Aiken** (Anexo 4 del proyecto de investigaciÃ³n), alcanzando un **Ã­ndice global de $V = 0.981$** y dictamen **Aplicable**:

| Juez Experto | Grado AcadÃ©mico / FiliaciÃ³n | Fecha de Dictamen | Dictamen |
| :--- | :--- | :---: | :---: |
| **Dr. Ulises Sandro Quispe Gutierrez** | Doctor en Ciencias Â· Docente Principal, Universidad Nacional Micaela Bastidas de ApurÃ­mac | 21/11/2026 | Aplicable |
| **Mg. Javier Moreano CÃ³rdova** | Maestro en Docencia Universitaria Â· Docente EP IngenierÃ­a de Sistemas, Universidad Andina del Cusco | 23/11/2026 | Aplicable |
| **Mg. Tula Anaya Bellido** | Maestro Â· Docente a tiempo completo, Universidad TecnolÃ³gica de los Andes | 02/12/2026 | Aplicable |

* **Consistencia interna y usabilidad (Prueba Piloto, $n = 30$):** Se evalÃºa por dimensiÃ³n mediante el coeficiente **alfa de Cronbach** ($lpha \ge 0.70$) y la **Escala de Usabilidad del Sistema (SUS)** en su versiÃ³n validada al espaÃ±ol (criterio de aceptaciÃ³n $\ge 68$ puntos), ademÃ¡s de pruebas funcionales de caja negra bajo **ISO/IEC 25010:2023**.
* **Muestra definitiva:** $n = 344$ estudiantes elegibles de pregrado de la Filial Cusco en el semestre **2026-II** (fÃ³rmula de Cochran para poblaciÃ³n finita $N pprox 3\,200$, $95\%$ de confianza, $e = 0.05$).

---

## Ã‰tica, Privacidad y Permisos del Sistema

RAIO cumple con la **Ley N.Â° 29733** (*Ley de ProtecciÃ³n de Datos Personales del PerÃº*) y su Reglamento (**D.S. N.Â° 016-2024-JUS**):

* **SeudonimizaciÃ³n estricta:** La base de datos del aplicativo **no almacena nombres, apellidos, DNI ni correos electrÃ³nicos**. La tabla de correspondencia se custodia cifrada (AES-256) fuera del servidor de recolecciÃ³n y se destruye al aprobarse el informe final.
* **Sin acceso a actas ni ERP institucional:** Las notas son declaradas voluntariamente por cada estudiante con su portal a la vista.
* **Permisos mÃ­nimos y opcionales en Android:**
  * `INTERNET`: ComunicaciÃ³n cifrada por **HTTPS** con el servidor.
  * `CAMERA` *(opcional)*: Lectura rÃ¡pida del cÃ³digo QR de acceso.
  * `PACKAGE_USAGE_STATS` *(estrictamente opcional)*: Solo si el estudiante lo autoriza explÃ­citamente en el consentimiento informado, registra mÃ©tricas agregadas de los Ãºltimos 7 dÃ­as (tiempo diario promedio, uso nocturno 22:00â€“06:00, nÃºmero de desbloqueos y top 15 aplicaciones) para contrastar el autorreporte, **sin acceder jamÃ¡s a mensajes, fotografÃ­as, contactos, ubicaciÃ³n ni contenidos personales**. Quien no otorgue este permiso participa en igualdad de condiciones.

Detalle completo en [docs/PERMISOS_Y_PRIVACIDAD.md](docs/PERMISOS_Y_PRIVACIDAD.md).

---

## Estructura del Repositorio

```text
RAIO-utea/
â”œâ”€â”€ assets/
â”‚   â”œâ”€â”€ raio-hero-banner.svg          # Banner principal animado de identidad RAIO
â”‚   â””â”€â”€ raio-arquitectura.svg         # Diagrama animado de flujo cliente-servidor
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ ARQUITECTURA_MOBILE_D.md      # Fases Mobile-D, requisitos RF1â€“RF10 y modelo de datos
â”‚   â”œâ”€â”€ VALIDACION_INSTRUMENTOS.md    # Consolidado V de Aiken (3 expertos), Cronbach y SUS
â”‚   â””â”€â”€ PERMISOS_Y_PRIVACIDAD.md      # Protocolo Ã©tico, Ley N.Â° 29733 y permisos Android
â”œâ”€â”€ CITATION.cff                      # Metadatos oficiales de citaciÃ³n acadÃ©mica (APA / BibTeX)
â”œâ”€â”€ LICENSE                           # Licencia MIT + atribuciÃ³n acadÃ©mica
â””â”€â”€ README.md                         # DocumentaciÃ³n principal del proyecto
```

---

## CÃ³mo Citar este Software

Si utilizas o revisas este repositorio con fines acadÃ©micos o de auditorÃ­a metodolÃ³gica, puedes citarlo mediante el botÃ³n **"Cite this repository"** de GitHub (`CITATION.cff`) o en formato **APA 7.Âª ediciÃ³n**:

> Castro MuÃ±oz, V. M. (2026). *RAIO: AplicaciÃ³n mÃ³vil y consola web para analizar uso de dispositivos mÃ³viles y rendimiento acadÃ©mico en universitarios (v1.0.0)* [Software]. Universidad TecnolÃ³gica de los Andes, Cusco, PerÃº. https://github.com/mija450/RAIO-utea

