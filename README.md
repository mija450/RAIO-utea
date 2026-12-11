<div align="center">
  <img src="assets/banner.png" alt="RAIO — Aplicación móvil" width="100%" />
  <h1>RAIO</h1>
  <p><strong>Research on Academic Interaction and Outcomes</strong></p>
  <p>Sistema móvil y web desarrollado para la investigación de tesis: <em>«Aplicación móvil para analizar uso de dispositivos móviles y rendimiento académico en universitarios, Universidad Tecnológica de los Andes, Cusco, 2026»</em>.</p>
  <p>
    <a href="https://mija450.github.io/RAIO-utea/"><img src="https://img.shields.io/badge/Probar_demo_web-0E8F9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Probar demo web" /></a>
    <a href="https://github.com/mija450/RAIO-utea"><img src="https://img.shields.io/badge/Repositorio-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Repositorio" /></a>
  </p>
  <p>
    <a href="#sobre-el-proyecto-de-tesis">Proyecto de tesis</a> ·
    <a href="#variables-e-instrumentos">Variables e instrumentos</a> ·
    <a href="#cómo-participar">Cómo participar</a> ·
    <a href="#demo-en-navegador">Demo</a> ·
    <a href="#privacidad-y-ética">Privacidad</a> ·
    <a href="#tecnología">Tecnología</a>
  </p>
</div>

<p align="center"><img src="assets/divider.svg" width="100%" alt="Separador animado RAIO" /></p>

## Sobre el proyecto de tesis

**RAIO** es una aplicación móvil y web desarrollada en el marco de una tesis de pregrado de la **Escuela Profesional de Ingeniería de Sistemas e Informática** de la **Universidad Tecnológica de los Andes (Filial Cusco)** durante el semestre académico **2026-II**.

El propósito del estudio es analizar la relación entre los hábitos de uso del teléfono inteligente dentro de las clases presenciales y el rendimiento académico de los estudiantes universitarios, evaluando además la funcionalidad y usabilidad del aplicativo construido.

* **Enfoque y alcance:** Investigación cuantitativa, aplicada con base tecnológica y de diseño no experimental, transversal y correlacional (analiza asociaciones entre variables sin establecer causalidad ni restringir el uso del celular).
* **Población y muestra:** Dirigida a estudiantes de pregrado mayores de 18 años matriculados en el semestre **2026-II** en la Filial Cusco (marco aproximado de 3 200 estudiantes y muestra probabilística de **344 participantes**).
* **Aporte práctico:** Sustituye las encuestas en papel y la digitación manual mediante una plataforma integrada que recoge los datos de forma ordenada, calcula automáticamente los indicadores académicos y entrega a cada participante un perfil visual con recomendaciones orientativas de autorregulación digital.

<p align="center"><img src="assets/divider-flujo.svg" width="100%" alt="Separador de flujo animado RAIO" /></p>

## Variables e instrumentos

El estudio evalúa dos variables principales mediante instrumentos integrados directamente en **RAIO**:

### 1. Uso de dispositivos móviles (Cuestionario digital)

Se mide mediante un cuestionario de **12 ítems** en escala tipo Likert (*1 = Nunca* a *5 = Siempre*), referido a las últimas cuatro semanas de clases presenciales y organizado en cuatro dimensiones independientes (de 3 a 15 puntos cada una):

| Dimensión | Ítems | Aspectos que evalúa en clase |
| :--- | :---: | :--- |
| **Uso académico-técnico** | `01 – 03` | Consulta de lecturas, documentos o videos explicativos del tema; acceso al aula virtual o plataformas académicas; y desarrollo de actividades indicadas por el docente. |
| **Uso no académico** | `04 – 06` | Respuesta a mensajes personales ajenos al curso, revisión de publicaciones o historias en redes sociales y visualización de videos no vinculados a la asignatura. |
| **Dependencia tecnológica** | `07 – 09` | Revisión del teléfono sin haber recibido notificaciones, dificultad para dejar de usarlo en clase e interrupción inmediata de la actividad ante cada notificación. |
| **Distracción académica** | `10 – 12` | Pérdida de comprensión de la explicación del docente al usar el celular, dificultad para retomar la actividad de clase y pérdida de indicaciones en prácticas o talleres. |

> De forma complementaria y **totalmente opcional**, los participantes en Android pueden autorizar la lectura retrospectiva de estadísticas generales de uso de los últimos 7 días (promedio diario de pantalla, uso nocturno, número de desbloqueos y aplicaciones más usadas), sin acceder a mensajes, fotografías, contactos ni contenidos.

### 2. Rendimiento académico (Ficha de declaración voluntaria)

Dado que no se accede directamente a los registros administrativos de la universidad, cada participante consulta sus calificaciones finales del semestre **2026-II** en su propio portal estudiantil y registra voluntariamente sus asignaturas cursadas (excluidos los retiros formales), créditos y notas finales en escala vigesimal (`0` a `20`, aprobada `≥ 11`). Con esos datos, **RAIO** valida los rangos y calcula automáticamente dos indicadores:

* **Promedio Ponderado Semestral (PPS):** Media de las notas finales ponderadas por los créditos de cada asignatura (`0.00` a `20.00`).
* **Tasa de Asignaturas Aprobadas (TAA):** Porcentaje de asignaturas aprobadas respecto al total de asignaturas efectivamente cursadas en el semestre (`0.00 %` a `100.00 %`).

### 3. Verificación de calidad del software

Para comprobar que la aplicación es apta para la recolección de datos, el proyecto evalúa su **adecuación funcional** mediante casos de prueba de caja negra y su **usabilidad** mediante la Escala de Usabilidad del Sistema (**SUS**) aplicada en una prueba piloto de 30 estudiantes.

<p align="center"><img src="assets/divider-segmentos.svg" width="100%" alt="Separador segmentado animado RAIO" /></p>

## Cómo participar

La participación toma entre **15 y 25 minutos** en total y se realiza en dos etapas encadenadas:

1. **Acceso:** Ingresas con el código seudonimizado y PIN enviados a tu correo institucional (sin escribir tu nombre ni DNI).
2. **Consentimiento informado:** Revisas las condiciones del estudio y confirmas tu participación voluntaria (exclusivo para estudiantes de 18 años o más).
3. **Cuestionario de uso móvil (Etapa 1):** Respondes las 12 preguntas sobre tus hábitos con el celular en clases presenciales.
4. **Estadísticas de uso (opcional):** En Android decides si autorizas o no la lectura del historial general de pantalla; si prefieres omitirlo, continúas igual.
5. **Registro de calificaciones (Etapa 2):** Con tu portal estudiantil a la vista, ingresas tus cursos, créditos y notas finales del 2026-II para el cálculo automático de tu **PPS** y **TAA**.
6. **Resultados y recomendaciones:** Al finalizar, visualizas el resumen de tus respuestas junto con sugerencias prácticas para gestionar tu atención en clase.

> Si utilizas iPhone o no dispones de espacio en tu teléfono, puedes completar ambas etapas desde cualquier navegador mediante la **versión web** de RAIO con las mismas credenciales.

<p align="center"><img src="assets/divider.svg" width="100%" alt="Separador animado RAIO" /></p>

## Demo en navegador

Puedes explorar la interfaz y el flujo completo de RAIO directamente desde tu navegador o escaneando el código QR, sin necesidad de instalar la aplicación:

<table>
  <tr>
    <td width="60%" valign="middle">
      <h3>Demostración pública</h3>
      <p>Permite recorrer las pantallas del cuestionario y visualizar un ejemplo de resultados con datos simulados.</p>
      <p>
        <a href="https://mija450.github.io/RAIO-utea/"><img src="https://img.shields.io/badge/Abrir_demo_web-0E8F9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Abrir demo web" /></a>
      </p>
      <sub>Esta demostración es solo ilustrativa y no registra respuestas oficiales.</sub>
    </td>
    <td width="40%" align="center" valign="middle">
      <a href="https://mija450.github.io/RAIO-utea/"><img src="assets/qr.png" width="180" alt="Código QR de la demo web de RAIO" /></a><br />
      <sub>Escanear desde el celular</sub>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider-flujo.svg" width="100%" alt="Separador de flujo animado RAIO" /></p>

## Privacidad y ética

El manejo de la información se rige por principios éticos de investigación y por la **Ley N.° 29733 (Ley de Protección de Datos Personales)**:

* **Datos seudonimizados:** Las respuestas se almacenan vinculadas únicamente a un código de participación (por ejemplo, `EST-001`), sin nombres, correos ni número de documento en la aplicación.
* **Sin intervención en el dispositivo:** RAIO no bloquea aplicaciones, no limita el tiempo de uso ni modifica la configuración de tu teléfono.
* **Sin acceso a sistemas institucionales:** Cada estudiante consulta sus propias calificaciones en su portal y las declara voluntariamente.
* **Permiso de uso opcional:** La lectura de estadísticas de Android solo toma tiempos generales de uso; jamás accede a mensajes, fotos, contactos, ubicación ni contraseñas.
* **Retiro voluntario:** Puedes solicitar la eliminación de tus datos dentro del plazo establecido en el estudio sin necesidad de dar explicaciones.

<details>
  <summary><strong>Preguntas frecuentes</strong></summary>
  <br />
  <p><strong>¿Debo mantener instalada la app durante siete días?</strong><br />
  No. Si autorizas el permiso de uso en Android, la app lee el historial retrospectivo que el propio teléfono ya tiene guardado. Solo consérvala hasta confirmar que tus respuestas se enviaron.</p>
  <p><strong>¿Qué pasa si pierdo la conexión a internet?</strong><br />
  La aplicación guarda tus respuestas pendientes en el teléfono para enviarlas cuando vuelvas a tener conexión.</p>
  <p><strong>¿RAIO diagnostica adicción al celular?</strong><br />
  No. No realiza diagnósticos clínicos ni garantiza mejores notas; solo analiza asociaciones estadísticas y muestra un resumen orientativo de tus hábitos en clase.</p>
</details>

<p align="center"><img src="assets/divider-segmentos.svg" width="100%" alt="Separador segmentado animado RAIO" /></p>

## Tecnología

<p align="center">
  <img src="assets/banner_2.png" width="100%" alt="Tecnología utilizada en RAIO" />
</p>

RAIO está desarrollada bajo la metodología ágil **Mobile-D** como una arquitectura cliente-servidor que reduce errores de digitación y agiliza el procesamiento estadístico:

* **Aplicación móvil y web:** Desarrollada en **Flutter** y **Dart** para dispositivos Android y navegadores web.
* **Servicios y base de datos:** API REST en **PHP** sobre **HTTPS** y almacenamiento relacional en **MySQL**, con exportación estructurada para análisis en **IBM SPSS Statistics**.

<details>
  <summary><strong>Ver esquema del sistema</strong></summary>
  <br />
  <p align="center">
    <img src="assets/raio-arquitectura.svg" alt="Arquitectura del sistema RAIO" width="100%" />
  </p>
</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="Separador animado RAIO" /></p>

<div align="center">
  <img src="assets/raio-app-logo.png" alt="Logo de RAIO" width="76" />
  <p><strong>RAIO</strong> · Research on Academic Interaction and Outcomes</p>
  <p>
    <a href="https://mija450.github.io/RAIO-utea/">Demo web</a> ·
    <a href="https://github.com/mija450/RAIO-utea">Repositorio</a>
  </p>
  <sub>Universidad Tecnológica de los Andes · Cusco, Perú · 2026</sub>
</div>
