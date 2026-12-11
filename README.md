## Tecnología y desarrollo

<p><code>06 / DESARROLLO</code></p>

**RAIO** integra una aplicación móvil nativa, servicios REST de recepción segura y un panel web administrativo para la gestión autorizada de los datos de investigación. Su construcción sigue la metodología ágil **Mobile-D**, priorizando la trazabilidad, la integridad de los registros y la facilidad de análisis estadístico.

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>📱 Aplicación Móvil</h4>
      <p><code>Flutter</code> · <code>Dart</code> · <code>Android SDK</code></p>
      <ul>
        <li>Cuestionario digital interactivo.</li>
        <li>Consulta opcional del historial de uso de Android.</li>
        <li>Visualización de resultados y recomendaciones.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h4>⚙️ Servidor y API REST</h4>
      <p><code>PHP</code> · <code>JSON</code> · <code>HTTPS</code></p>
      <ul>
        <li>Autenticación mediante código, PIN o QR.</li>
        <li>Recepción, validación y control de duplicados.</li>
        <li>Procesamiento seguro del flujo de respuestas.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h4>🗄️ Panel Web y Base de Datos</h4>
      <p><code>MySQL</code> · <code>SPSS</code></p>
      <ul>
        <li>Gestión autorizada de registros del estudio.</li>
        <li>Separación entre datos técnicos y de investigación.</li>
        <li>Exportación estructurada para análisis en SPSS.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Metodología-Mobile--D-0E8F9C?style=for-the-badge" alt="Mobile-D" />
  <img src="https://img.shields.io/badge/Exportación-SPSS-CC2927?style=for-the-badge" alt="SPSS" />
</p>

<details>
  <summary><strong>Conocer la arquitectura de RAIO</strong></summary>
  <br />
  <p align="center">
    <img src="assets/raio-arquitectura.svg" alt="Diagrama de arquitectura del ecosistema RAIO" width="100%" />
  </p>
  <table>
    <thead>
      <tr>
        <th align="left">Capa del sistema</th>
        <th align="left">Tecnología</th>
        <th align="left">Función principal</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Cliente móvil</strong></td>
        <td>Flutter / Dart</td>
        <td>Captura de respuestas, lectura retrospectiva opcional de <code>UsageStats</code> en Android y respaldo local ante pérdida de conexión.</td>
      </tr>
      <tr>
        <td><strong>Capa de servicios</strong></td>
        <td>PHP (API REST)</td>
        <td>Validación de credenciales de participación, sanitización de peticiones y enrutamiento hacia la base de datos.</td>
      </tr>
      <tr>
        <td><strong>Persistencia</strong></td>
        <td>MySQL</td>
        <td>Almacenamiento relacional desacoplado para resguardar la confidencialidad de cada participante.</td>
      </tr>
      <tr>
        <td><strong>Análisis y gestión</strong></td>
        <td>Panel Web / SPSS</td>
        <td>Monitoreo del avance de recolección y generación de matrices limpias para pruebas estadísticas.</td>
      </tr>
    </tbody>
  </table>
</details>

<details>
  <summary><strong>Consultar documentación y manuales del proyecto</strong></summary>
  <br />
  <table>
    <thead>
      <tr>
        <th align="left">Recurso</th>
        <th align="left">Descripción</th>
        <th align="left">Dirigido a</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Guía de participación</strong></td>
        <td>Pasos para el ingreso con código/PIN, lectura del consentimiento informado y envío seguro de respuestas.</td>
        <td>Estudiantes participantes</td>
      </tr>
      <tr>
        <td><strong>Protocolo de privacidad y ética</strong></td>
        <td>Alcance del permiso opcional de estadísticas de uso y garantías de anonimato y confidencialidad.</td>
        <td>Comunidad universitaria</td>
      </tr>
      <tr>
        <td><strong>Manual técnico y despliegue</strong></td>
        <td>Estructura del proyecto en Flutter, endpoints de la API en PHP, esquema MySQL y exportación a SPSS.</td>
        <td>Investigadores y evaluadores</td>
      </tr>
      <tr>
        <td><strong>Demostración interactiva</strong></td>
        <td>Entorno web de prueba con datos simulados para explorar la interfaz sin instalar el APK.</td>
        <td>Público general</td>
      </tr>
    </tbody>
  </table>
</details>

---

## Proyección

**RAIO** demuestra cómo la ingeniería de software puede fortalecer la investigación educativa y promover una reflexión informada sobre los hábitos digitales en la educación superior[cite: 1]. Su arquitectura modular permite servir como base metodológica y tecnológica para futuros estudios y adaptaciones en otros contextos universitarios, sujetos a las evaluaciones y autorizaciones institucionales correspondientes[cite: 1].

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 / INVESTIGACIÓN</h4>
      <p>Facilita la recolección estructurada y verificable de datos para analizar la relación entre el uso del móvil y el rendimiento académico.</p>
    </td>
    <td width="50%" valign="top">
      <h4>02 / CONCIENCIA DIGITAL</h4>
      <p>Fomenta el autoconocimiento estudiantil mediante métricas comprensibles y recomendaciones orientativas sobre hábitos tecnológicos.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 / ESCALABILIDAD</h4>
      <p>Permite adaptar instrumentos, dimensiones y parámetros de evaluación a distintas carreras, ciclos o instituciones educativas.</p>
    </td>
    <td width="50%" valign="top">
      <h4>04 / INNOVACIÓN EDUCATIVA</h4>
      <p>Integra desarrollo móvil multiplataforma y procesamiento automatizado para reducir errores de digitación y agilizar el análisis.</p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Línea divisoria multicolor RAIO" />
</p>

<div align="center">
  <img src="assets/raio-app-logo.png" alt="Logotipo oficial de RAIO" width="84" />
  <h2>RAIO</h2>
  <p><strong>Research on Academic Interaction and Outcomes</strong></p>
  <p><strong>Investigar · Comprender · Innovar</strong></p>
  <p>
    <a href="https://mija450.github.io/RAIO-utea/"><img src="https://img.shields.io/badge/EXPLORAR-DEMOSTRACIÓN-0E8F9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Explorar demostración" /></a>
    <a href="https://github.com/mija450/RAIO-utea"><img src="https://img.shields.io/badge/VER-REPOSITORIO-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Repositorio del proyecto" /></a>
  </p>
  <sub>Tecnología aplicada a la educación y la investigación · Cusco, Perú · 2026</sub>
</div>
