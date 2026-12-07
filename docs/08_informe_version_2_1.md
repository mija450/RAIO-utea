# 8. Informe técnico · RAIO 2.1 (unificación de la base de datos y estabilización de la app)

**Fecha:** 23-11-2026 · **Fase Mobile-D:** Estabilización (con correcciones de Producción)
**Alcance:** app Flutter (`raio_appflutter/Raio`), API PHP y panel (`backend`), base MySQL.

---

## 8.1 Diagnóstico inicial

| N.° | Severidad | Hallazgo | Evidencia |
|---|---|---|---|
| D1 | **Crítica (metodológica)** | La app **nunca mostraba el instrumento oficial**. Buscaba los ítems en claves que la API no envía (`items`, `preguntas`, `dimensiones`), mientras la API los entrega en `cuestionario.secciones[].items`. Por eso siempre usaba 12 preguntas escritas en el código, **con otra redacción** y con dimensiones inexistentes en la tesis («Distracción y Atención en Clase», «Gestión del Tiempo Académico», «Apoyo al Aprendizaje Universitario», «Autorregulación y Control Digital»). Como los ID 1–12 coincidían con la base, el servidor **aceptaba** esas respuestas como si fueran del instrumento oficial. | `cuestionario_flow_screen.dart` (v2.0), líneas 95–180 y 247–296 |
| D2 | Crítica | Dos sistemas de datos además de MySQL `raio`: el panel Flutter web compilado en `RAIO/admin/` escribía en **Firebase Realtime Database** (`raio-ed70a`, acceso público) y el prototipo `backend_api/` creaba la base **`raio_utea_2026`** con datos sembrados (edades, escuelas y minutos ficticios, puntajes por defecto `9`). | `admin/main.dart.js`, `backend_api/database.sql` |
| D3 | Crítica | La app **no compilaba**: 150 errores de `dart analyze` (genéricos rotos en `api_service.dart`, clase `ApiService` inexistente, parámetro `reporteInicial` inexistente en la pantalla de resultados usada por el registro académico). | Análisis con Flutter 3.44.8 |
| D4 | Alta (seguridad) | Contraseñas de administrador e investigador escritas en `login_screen.dart`, `admin_screen.dart` y `api.php`. | Código del prototipo |
| D5 | Alta (ética) | Si el servidor rechazaba el consentimiento, la app **ignoraba el error** y continuaba; la cola sin conexión **aceptaba automáticamente** el cruce académico en nombre del estudiante. | `_confirmarConsentimiento`, `sincronizarPendientesOffline` |
| D6 | Alta (metodológica) | El informe al estudiante asignaba niveles **Bajo/Medio/Alto** (cortes 6 y 11) y **«En riesgo académico / Regular / Bueno / Sobresaliente»**, que no están definidos por el instrumento ni por la tesis. | `ParticipanteController::buildStudentReport` |
| D7 | Alta (integridad) | Una declaración del estudiante podía **sobrescribir en silencio** el PPS/TAA oficial importado por el investigador, y ambos orígenes eran indistinguibles. | `registrarAcademico` (`ON DUPLICATE KEY UPDATE`) |
| D8 | Media | La SUS era opcional para todos (el servidor la rechaza en el grupo de estudio y la exige en el piloto) y sus ID de respaldo (1–10) no coincidían con la base (13–22). | Flujo del cuestionario |
| D9 | Media | URL del servidor fija (`127.0.0.1:8080`, `192.168.18.64`): en un teléfono físico `127.0.0.1` es el propio teléfono. El logotipo UTEA nunca cargaba (ruta inexistente). | `raio_api_service.dart`, `raio_theme.dart` |
| D10 | Media | El PIN se guardaba siempre en texto plano en el teléfono; valores sociodemográficos preseleccionados (sesgo de respuesta). | `home_screen.dart`, flujo del cuestionario |
| D11 | Baja | Scripts de compilación y CI apuntaban a `app_flutter/`, carpeta que no existe. | `tools/`, `.github/` |

El **backend y el panel PHP** estaban bien construidos (118/118 pruebas de integración aprobadas al iniciar): se conservaron y solo se corrigieron D6 y D7 y se agregaron funciones.

## 8.2 Arquitectura resultante (una sola base)

```
Teléfono Android (app Flutter) ──HTTP/HTTPS──▶  API REST PHP  ──PDO──▶  MySQL «raio» (única)
                                                  ▲
Navegador de la PC (panel /backend/public/admin) ─┘
```
- `RAIO/admin/` ahora redirige al panel PHP; el panel Flutter/Firebase fue retirado.
- `backend_api/` (prototipo) fue retirado. Su base `raio_utea_2026` se respalda y puede eliminarse con `bin/unificar_bd.php` (ver 8.4).
- La app no conoce credenciales de MySQL ni se conecta a la base.

## 8.3 Cambios por componente

### App Flutter
| Archivo | Cambio |
|---|---|
| `lib/services/raio_api_client.dart` (nuevo) | Cliente HTTP en Dart puro: formato único de errores, mensajes comprensibles (sin red, IP o ruta equivocada, MySQL apagado), cola local con el mismo UUID (sin duplicados), renovación de sesión, borrador del cuestionario. Probado en la VM de Dart. |
| `lib/models/raio_models.dart` (nuevo) | Contrato de la API. Rechaza un instrumento incompleto (no se muestra un cuestionario parcial). Vista previa de PPS/TAA con la misma fórmula del servidor. |
| `lib/screens/cuestionario_flow_screen.dart` | Reescrito: consentimiento con las dos declaraciones obligatorias y errores visibles; datos generales **sin valores preseleccionados**; 12 ítems del servidor en 4 secciones neutras con la escala del instrumento; SUS solo en el piloto; revisión final; comprobante; borrador automático. |
| `lib/screens/home_screen.dart` | Estado de conexión, aviso de envíos pendientes, «Recordar PIN» opcional (desactivado por defecto), pegar credencial copiada, retiro de datos. |
| `lib/screens/conexion_screen.dart` (nuevo) | Configurar la IP de la PC con XAMPP (puerto y carpeta), prueba de `/salud` y guía de solución de problemas. Bloquea `localhost`/`127.0.0.1`. |
| `lib/screens/resultados_screen.dart`, `registro_academico_screen.dart` | Leen el informe real de la API; muestran fuente del dato, fórmula y nota mínima del servidor; revisión antes de enviar; corrección de notas. |
| `lib/screens/estudio_screen.dart` (nuevo) | Finalidad del estudio, responsables y tratamiento de datos (Ley N.° 29733) desde el servidor. |
| `lib/widgets/raio_ui.dart` (nuevo) | Componentes comunes (tarjetas, avisos, botones con carga, barra superior, campos de credencial). Misma identidad visual (paleta y logotipos RAIO/UTEA). |
| `android/…` | Nombre «RAIO»; HTTP permitido solo en compilaciones de red local (`raio.permitirHttp`); firma opcional con `key.properties`. |
| `_legado_no_compila/` | Código del prototipo retirado de `lib/` (no se borró). |

### Backend y panel
| Archivo | Cambio |
|---|---|
| `database/migrations/004_fuente_academica.sql` | Columna `fuente` (`importacion_oficial` / `declaracion_estudiante`) que clasifica los registros existentes sin modificarlos; `codigo_asignatura` ampliado a 80 caracteres; vista de análisis con créditos y fuente; parámetro `permitir_declaracion_academica`. |
| `ParticipanteController.php` | Declaración académica: no sobrescribe actas oficiales (409), bitácora con valor anterior, condición calculada con la nota mínima configurada. Informe sin niveles inventados (ver 8.5). |
| `AcademicImportService.php` | La importación oficial prevalece y deja en la bitácora la declaración reemplazada. |
| `ExportService.php`, `ExportController.php` | Variables `CREDITOS` y `FUENTE_ACAD` en la matriz y la sintaxis SPSS; nuevas exportaciones de asignaturas y padrón. |
| `BackupService.php`, `RespaldoController.php`, `bin/unificar_bd.php` | Respaldo SQL en PHP (sin mysqldump), verificación por restauración en esquema temporal, migración segura, retiro de bases legadas solo con respaldo verificado. Botón de respaldo en Configuración. |
| Panel (`academico.js`, `exportar.js`, `configuracion.js`) | Fuente de cada registro académico, nuevas descargas, respaldo. |
| `storage/.htaccess`, `RAIO/.htaccess`, `RAIO/index.html` | Protección de respaldos y archivos internos en Apache; acceso directo al panel. |

## 8.4 Procedimiento de unificación en su computadora

1. Encienda Apache y MySQL en XAMPP.
2. Ejecute `tools\unificar_bd_xampp.bat` (diagnóstico) y luego `tools\unificar_bd_xampp.bat --migrar`.
3. Revise `backend\storage\respaldos\<fecha>\manifiesto.json`.
4. Cuando lo haya revisado: `C:\xampp\php\php.exe backend\bin\unificar_bd.php --retirar=raio_utea_2026 --confirmar`.
5. En la consola de Firebase, cierre las reglas o elimine el proyecto `raio-ed70a`.

Probado en este entorno con una copia simulada de su servidor (base `raio` v2.0 con 35 participantes, 470 respuestas y 2 declaraciones del estudiante + `raio_utea_2026` con 1 311 filas): ambos respaldos verificados, migración aplicada, **ninguna tabla perdió filas**, las 2 declaraciones quedaron clasificadas como `declaracion_estudiante` y la base legada se eliminó solo después de confirmar el respaldo.

## 8.5 Conflictos entre documentos, código y encargo (requieren decisión del investigador)

| N.° | Conflicto | Qué hice | Decisión pendiente |
|---|---|---|---|
| C1 | **Datos recogidos con la app anterior.** Hasta la v2.0 los estudiantes respondían preguntas con **otra redacción** que el instrumento del Anexo 3 (D1). | No se borró nada. Los envíos de esa versión se identifican en la base por `envios.version_app = '2.0.0'` (la app nueva envía `2.1.0`). | Con su asesora, decidir si esos registros (si los hay, p. ej. del piloto) se excluyen o se vuelven a aplicar. |
| C2 | El consentimiento vigente (v1.0) dice que el PPS y la TAA se obtienen **de las actas oficiales**; el encargo pide además el **registro voluntario** del estudiante. | Se conservan ambas vías en la misma tabla, con la fuente identificada; la oficial siempre prevalece; la declaración puede desactivarse en **Configuración → Académico**. La matriz SPSS incluye `FUENTE_ACAD` para filtrar. | Si se usarán notas declaradas, el consentimiento y el apartado metodológico deberían mencionarlo (y volver al Comité de Ética). |
| C3 | Nota mínima aprobatoria **10.50** y exclusión de retiros: valores provisionales marcados «VERIFICAR» desde la v2.0. | No se cambiaron ni se escribieron en la app: la app los recibe del servidor. | Confirmar con el reglamento académico UTEA vigente. |
| C4 | El informe al estudiante clasificaba en Bajo/Medio/Alto y en niveles de rendimiento sin respaldo en el instrumento. | Se reemplazaron por el puntaje (3–15), el promedio por ítem y la **etiqueta de la propia escala** (Nunca … Siempre), con un aviso de que no es un diagnóstico. | — |
| C5 | Las orientaciones se activan cuando la frecuencia media de una dimensión es ≥ 4 («Casi siempre») o ≥ 3 («A veces»). Es una decisión de diseño de la app, no un baremo de la tesis. | Se redactaron como sugerencias generales, sin juicio clínico. | Revisar el texto con su asesora; si no se desean, pueden retirarse sin afectar los datos. |
| C6 | El encargo pide «organizar las preguntas según sus cuatro dimensiones»; la documentación del proyecto (M3) decidió **no mostrar el nombre de la dimensión** para no inducir respuestas. | Se mantienen 4 secciones de 3 ítems («Sección n de 4»), con la clave de dimensiones en la base. | — |
| C7 | «Acceso mediante código QR»: el QR de las colillas codifica el **enlace de descarga del APK** (diseño v2.0). | La app permite pegar una credencial copiada; no se agregó lectura por cámara (requiere permiso de cámara y una dependencia nativa que no pude compilar aquí). | Decidir si el QR debe contener la credencial (código + PIN). |
| C8 | Muestra 344 (Cochran) vs. diseño censal mencionado en encargos previos. | Sigue siendo un parámetro editable; los códigos se generan en lotes de cualquier tamaño. | — |
| C9 | No se adjuntaron los documentos de la tesis a esta sesión. | Se usaron como referencia los textos del proyecto que ya están en el sistema (ítems, escala, consentimiento, fórmulas y la auditoría v2.0). | Comparar con la versión vigente de la tesis. |

## 8.6 Pruebas ejecutadas

| Prueba | Herramienta | Resultado |
|---|---|---|
| Integración de la API con MySQL real (RF1–RF10, seguridad, importación, estadística, exportación, **nueva sección de declaración académica y fuente del dato**) | `backend/tests/ejecutar_pruebas.sh` | **141/141** (eran 118; +23 nuevas) |
| Análisis estático de la app con el código fuente de Flutter 3.44.8 + `flutter_lints` | `dart analyze` | **0 incidencias** (antes: 150 errores) |
| Cliente de la app con servidor simulado (URL desde IP, errores, UTF-8, cola offline, PPS/TAA) | `tool/pruebas_unitarias.dart` | **20/20** |
| Extremo a extremo: cliente real de la app → Apache (ruta tipo XAMPP `/RAIO_v2.0.0/RAIO/backend/public`) → PHP → MySQL → panel | `tool/prueba_humo_api.dart` | **39/39** en base vacía y **38/38** en una segunda corrida con datos previos |
| Instalación desde cero con el SQL completo (phpMyAdmin) | `raio_instalacion_completa.sql` | Correcta (4 migraciones registradas) |
| Unificación con respaldo verificado, migración y retiro de base legada | `bin/unificar_bd.php` | Correcta (ver 8.4) |
| Panel en navegador (Chromium sin interfaz): ingreso y 8 secciones | Playwright | Sin errores de JavaScript |
| Protección de archivos por Apache (`.env`, `.sql`, respaldos) | curl | 403 en los tres casos |

Lo verificado en la prueba de extremo a extremo incluye: PIN incorrecto, consentimiento parcial rechazado, cuestionario bloqueado sin consentimiento, 12 ítems oficiales en 4 secciones, envío incompleto rechazado, comprobante, reintento sin duplicar, credencial de un solo uso, puntajes por dimensión iguales a la suma de sus ítems, PPS 13.55 y TAA 66.67 % calculados por créditos con retiro excluido (la vista previa de la app coincide), corte de red con cola local y sincronización sin duplicados, piloto con SUS, estudiante visible **una sola vez** en el panel y en la exportación SPSS, y retiro.

## 8.7 Lo que no pude verificar aquí

- **Compilación del APK y ejecución en un teléfono:** este entorno no tiene Android SDK y no puede descargar el motor de Flutter. La app pasó el análisis estático completo con el código de Flutter 3.44.8, pero **no se ha compilado ni visto en pantalla**. Ejecute `tools\compilar_apk.bat red_local` en su equipo e instale el APK; si aparece un error, envíeme el mensaje.
- Pruebas de widgets (`flutter test`) y la versión web.
- Conectividad en su red Wi-Fi y Firewall de Windows.

## 8.8 Pendientes antes del piloto

1. Ejecutar la unificación (8.4) y cerrar Firebase `raio-ed70a`.
2. Compilar e instalar el APK; probar en al menos un teléfono físico con un código `TST-` o de prueba.
3. Resolver C1, C2 y C3 con la asesora.
4. En `backend\.env` de producción: `APP_DEBUG=false`, `CORS_ALLOWED_ORIGINS` vacío o con el dominio del panel, usuario MySQL propio (no `root`) y `SETUP_TOKEN` vacío tras crear la cuenta.
5. Desactivar «Permitir datos de prueba» y eliminar los registros TST- antes de la recolección.

## 8.9 Correspondencia con Mobile-D

| Fase | Actividades de esta iteración |
|---|---|
| Exploración | Inventario de componentes y bases de datos; contraste del código con el instrumento (Anexo 3) y el consentimiento. |
| Inicialización | Entorno reproducible: PHP 8.3, MariaDB, Apache con la ruta de XAMPP, análisis con Flutter 3.44.8. |
| Producción | Cliente HTTP probado, flujo del cuestionario, conexión configurable, migración 004, exportaciones y respaldos. |
| Estabilización | 141 + 20 + 39 pruebas automatizadas, retiro del código que no compilaba, documentación y procedimiento de unificación. |
