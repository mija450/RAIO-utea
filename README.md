<div align="center">
  <img src="assets/banner.png" alt="RAIO — Aplicación móvil" width="100%" />
  <h1>RAIO</h1>
  <p><strong>Research on Academic Interaction and Outcomes</strong></p>
  <p>Sistema móvil y web desarrollado para el proyecto de investigación: <em>«Aplicación móvil para analizar uso de dispositivos móviles y rendimiento académico en universitarios, Universidad Tecnológica de los Andes, Cusco, 2026»</em>.</p>
  <p>
    <a href="https://mija450.github.io/RAIO-utea/"><img src="https://img.shields.io/badge/Probar_demo_web-0E8F9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Probar demo web" /></a>
    <a href="https://github.com/mija450/RAIO-utea"><img src="https://img.shields.io/badge/Repositorio-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Repositorio" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licencia-MIT-10B981?style=for-the-badge" alt="Licencia MIT" /></a>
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

**RAIO** es una aplicación móvil y web desarrollada en la **Escuela Profesional de Ingeniería de Sistemas e Informática** de la **Universidad Tecnológica de los Andes (Filial Cusco)** durante el semestre académico **2026-II**.

El estudio tiene como objetivo analizar la relación entre los hábitos de uso del teléfono inteligente dentro de las clases presenciales y el rendimiento académico de los estudiantes universitarios, verificando además la funcionalidad y usabilidad del aplicativo construido.

* **Enfoque y diseño:** Investigación cuantitativa, aplicada con base tecnológica y de diseño no experimental, transversal y correlacional. Analiza asociaciones estadísticas entre variables sin restringir el funcionamiento del celular ni interferir en las sesiones de clase.
* **Población y muestra:** Dirigida a estudiantes de pregrado mayores de 18 años matriculados en el semestre **2026-II** en la Filial Cusco (marco poblacional de aproximadamente 3 200 estudiantes y muestra probabilística aleatoria simple de **344 participantes**, respaldada por una prueba piloto presencial de 30 estudiantes).
* **Aporte práctico y académico:** Reemplaza las encuestas impresas y la digitación manual mediante una plataforma integrada que recoge los datos con validación automática, calcula los indicadores académicos del semestre y entrega a cada participante un perfil visual con recomendaciones orientativas de autorregulación digital.

<p align="center"><img src="assets/divider-flujo.svg" width="100%" alt="Separador de flujo animado RAIO" /></p>

## Variables e instrumentos

El sistema integra los instrumentos necesarios para medir las dos variables de investigación y evaluar la calidad del software:

### 1. Uso de dispositivos móviles (Cuestionario digital)

Se mide mediante un cuestionario autoadministrado de **12 ítems** en escala tipo Likert (*1 = Nunca* a *5 = Siempre*), referido a las cuatro últimas semanas de clases presenciales (`9 de noviembre al 5 de diciembre de 2026`). Los ítems se organizan en cuatro dimensiones independientes (de `3` a `15` puntos cada una):

| Dimensión | Ítems | Puntaje | Conductas evaluadas durante las clases |
| :--- | :---: | :---: | :--- |
| **Uso académico-técnico** | `01 – 03` | `3 – 15` | Consulta de lecturas, documentos o videos explicativos del curso; acceso al aula virtual o plataformas académicas; y realización de actividades indicadas por el docente. |
| **Uso no académico** | `04 – 06` | `3 – 15` | Respuesta a mensajes personales ajenos a la asignatura, revisión de publicaciones o historias en redes sociales y visualización de videos no relacionados con la clase. |
| **Dependencia tecnológica** | `07 – 09` | `3 – 15` | Revisión del teléfono sin haber recibido notificaciones, dificultad para dejar de usarlo en clase e interrupción inmediata de la actividad ante cada notificación. |
| **Distracción académica** | `10 – 12` | `3 – 15` | Dificultad para comprender la explicación del docente mientras se usa el celular, dificultad para retomar la actividad y pérdida de indicaciones en prácticas o talleres. |

> De forma complementaria y **totalmente opcional**, los participantes con dispositivos Android pueden autorizar el permiso *Acceso a datos de uso* para registrar estadísticas retrospectivas de los últimos 7 días (promedio diario de pantalla, uso nocturno entre 22:00 y 06:00, número de desbloqueos y las 15 aplicaciones más utilizadas), sin acceder a mensajes, fotos, contactos ni contenidos.

### 2. Rendimiento académico (Ficha de declaración voluntaria)

Dado que el estudio no accede de forma directa a las actas ni al sistema administrativo de la universidad, cada participante consulta sus calificaciones finales del semestre **2026-II** en su propio portal estudiantil y declara voluntariamente sus asignaturas efectivamente cursadas (excluyendo retiros formales), créditos y notas finales en escala vigesimal (`0` a `20`, aprobada `≥ 11`). Con esa información, **RAIO** valida los rangos y calcula automáticamente dos indicadores:

* **Promedio Ponderado Semestral (PPS):** Media de las notas finales ponderadas por los créditos de cada asignatura (`PPS = Σ(Ni × Ci) / ΣCi`, en escala de `0.00` a `20.00`).
* **Tasa de Asignaturas Aprobadas (TAA):** Porcentaje de asignaturas aprobadas respecto al total de asignaturas cursadas en el semestre (`TAA = (A / K) × 100`, de `0.00 %` a `100.00 %`).

### 3. Calidad del software y validación de instrumentos

* **Validez y confiabilidad:** El cuestionario fue validado mediante juicio de tres expertos con un coeficiente global **V de Aiken = 0.981** y se verifica en su consistencia interna mediante el **alfa de Cronbach** en la prueba piloto.
* **Funcionalidad y usabilidad:** Se comprueba la adecuación funcional mediante casos de prueba de caja negra sobre los requisitos del sistema y la usabilidad percibida mediante la **Escala de Usabilidad del Sistema (SUS)** aplicada al grupo piloto (criterio de aceptación `≥ 68` puntos).

<p align="center"><img src="assets/divider-segmentos.svg" width="100%" alt="Separador segmentado animado RAIO" /></p>

## Cómo participar

La participación es voluntaria, toma entre **15 y 25 minutos** en total y se desarrolla en dos etapas encadenadas:

1. **Acceso con credencial:** Ingresas con el código seudonimizado (por ejemplo, `EST-001`) y el PIN de acceso enviados a tu correo institucional, sin escribir tu nombre ni DNI.
2. **Consentimiento informado:** Revisas las condiciones, alcance y garantías del estudio y confirmas tu participación voluntaria (dirigido a estudiantes de 18 años o más).
3. **Cuestionario de hábitos de uso (Etapa 1):** Respondes los datos generales de control y las 12 preguntas sobre el uso de tu celular en clases presenciales.
4. **Estadísticas de uso (opcional):** En Android decides si autorizas o no la consulta del historial general de pantalla; si prefieres omitirlo, continúas con normalidad.
5. **Declaración de calificaciones (Etapa 2):** Con tu portal estudiantil a la vista, registras tus cursos, créditos y notas finales del semestre **2026-II**, revisas el resumen de verificación y confirmas el cálculo automático de tu **PPS** y **TAA**.
6. **Resultados y recomendaciones:** Al finalizar, visualizas tu perfil de uso por dimensiones junto con sugerencias prácticas de autorregulación digital.

> Si utilizas iPhone o no dispones de espacio libre en tu teléfono, puedes completar ambas etapas desde cualquier computadora o navegador mediante la **versión web** de RAIO utilizando las mismas credenciales.

<p align="center"><img src="assets/divider.svg" width="100%" alt="Separador animado RAIO" /></p>

## Demo en navegador

Puedes explorar la interfaz y recorrer el flujo completo de **RAIO** directamente desde tu navegador web o escaneando el código QR, sin necesidad de instalar la aplicación:

<table>
  <tr>
    <td width="60%" valign="middle">
      <img src="assets/utea-logo.png" alt="Universidad Tecnológica de los Andes" width="64" />
      <h3>Demostración pública</h3>
      <p>Permite conocer las pantallas del cuestionario, probar la declaración académica y visualizar un ejemplo de resultados con datos simulados.</p>
      <p>
        <a href="https://mija450.github.io/RAIO-utea/"><img src="https://img.shields.io/badge/Abrir_demo_web-0E8F9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Abrir demo web" /></a>
      </p>
      <sub>Esta demostración tiene fines ilustrativos y no registra respuestas oficiales del estudio.</sub>
    </td>
    <td width="40%" align="center" valign="middle">
      <a href="https://mija450.github.io/RAIO-utea/"><img src="assets/qr.png" width="180" alt="Código QR de la demo web de RAIO" /></a><br />
      <sub>Escanear desde el celular</sub>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider-flujo.svg" width="100%" alt="Separador de flujo animado RAIO" /></p>

## Privacidad y ética

El estudio se rige por principios éticos de investigación científica y por la **Ley N.° 29733 (Ley de Protección de Datos Personales)** y su Reglamento:

* **Datos seudonimizados:** Las respuestas se almacenan vinculadas únicamente a un código de participación, sin guardar nombres, correos electrónicos ni números de documento en la aplicación.
* **Sin intervención en el dispositivo:** RAIO no bloquea aplicaciones, no impone límites de tiempo ni altera la configuración de tu teléfono.
* **Sin acceso a sistemas institucionales:** Cada estudiante consulta sus propias calificaciones en su portal universitario y las ingresa voluntariamente.
* **Permiso de uso opcional:** La lectura de estadísticas de Android solo obtiene tiempos generales de uso; nunca accede a mensajes, fotografías, contactos, ubicación ni contraseñas.
* **Derecho de retiro:** Todo participante puede solicitar la eliminación de sus datos dentro del plazo establecido en la investigación (`hasta el 15 de enero de 2027`) sin necesidad de dar explicaciones.

<details>
  <summary><strong>Preguntas frecuentes</strong></summary>
  <br />
  <p><strong>¿Debo mantener instalada la app durante siete días para participar?</strong><br />
  No. Si autorizas el permiso de estadísticas de uso en Android, RAIO consulta el historial retrospectivo que el propio sistema ya tiene almacenado. Solo consérvala hasta confirmar que tus respuestas se enviaron correctamente.</p>
  <p><strong>¿Qué ocurre si pierdo la conexión a internet mientras respondo?</strong><br />
  La aplicación guarda tus datos pendientes en el dispositivo para completar el envío en cuanto recuperes la conexión.</p>
  <p><strong>¿Puedo participar si uso iPhone o no puedo instalar el APK?</strong><br />
  Sí. Puedes ingresar desde cualquier navegador en celular o computadora mediante la versión web oficial utilizando tu código y PIN asignados.</p>
  <p><strong>¿RAIO diagnostica adicción al celular?</strong><br />
  No. No realiza diagnósticos clínicos ni psicológicos ni garantiza mejores calificaciones; analiza asociaciones estadísticas y ofrece un resumen orientativo de tus hábitos en clase.</p>
</details>

<p align="center"><img src="assets/divider-segmentos.svg" width="100%" alt="Separador segmentado animado RAIO" /></p>

## Tecnología

<p align="center">
  <img src="assets/banner_2.png" width="100%" alt="Tecnología utilizada en RAIO" />
</p>

RAIO está desarrollada bajo la metodología ágil **Mobile-D** como una arquitectura cliente-servidor diseñada para minimizar errores de transcripción y agilizar el procesamiento estadístico:

* **Aplicación móvil y web:** Desarrollada en **Flutter** y **Dart** para dispositivos Android y navegadores web.
* **Servicios y base de datos:** API REST en **PHP** sobre **HTTPS** y almacenamiento relacional en **MySQL**, con validación de rangos, control de envío único por etapa y exportación estructurada para análisis en **IBM SPSS Statistics v. 26**.

<details>
  <summary><strong>Ver esquema general del sistema</strong></summary>
  <br />
  <p align="center">
    <img src="assets/raio-arquitectura.svg" alt="Arquitectura del sistema RAIO" width="100%" />
  </p>
</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="Separador animado RAIO" /></p>

<div align="center">
  <img src="assets/raio-app-logo.png" alt="Logo de RAIO" width="76" />
  <h2>RAIO</h2>
  <p><strong>Research on Academic Interaction and Outcomes</strong></p>
  <p>
    <a href="https://mija450.github.io/RAIO-utea/">Demo web</a> ·
    <a href="https://github.com/mija450/RAIO-utea">Repositorio</a>
  </p>
  <p><strong>Autor:</strong> Br. Vil Mijael Castro Muñoz · <strong>Asesora:</strong> Dra. Jaqueline Huaman Vargas</p>
  <sub>Escuela Profesional de Ingeniería de Sistemas e Informática · Universidad Tecnológica de los Andes · Cusco, Perú · 2026</sub>
</div>
