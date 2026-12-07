# 7. Trazabilidad de requisitos (Anexo 5) y registro de pruebas

## 7.1 Matriz RF1–RF10

| Cód. | Requisito (Anexo 5) | Implementación | Evidencia automatizada ya ejecutada | Evidencia pendiente para la tesis |
|---|---|---|---|---|
| RF1 | Acceso con código seudonimizado y PIN de un solo uso | `POST /participantes/acceso`; PIN de 6 dígitos con hash; bloqueo por intentos; código usado → `CREDENCIAL_UTILIZADA` | Backend: bloque «RF1»; prueba de humo: PIN incorrecto, ingreso, credencial usada | Capturas de la app con credencial válida, inexistente y usada |
| RF2 | Consentimiento antes del cuestionario, con fecha y hora | `consentimientos` (versión, SHA-256 del texto, `aceptado_en` con milisegundos); sin consentimiento la API no entrega ítems | Backend: «RF2»; prueba de humo: `CONSENTIMIENTO_REQUERIDO` y registro con fecha; prueba de widget (botón deshabilitado hasta aceptar) | Captura y consulta SQL |
| RF3 | Variables de control con rangos (horas 0–24, min 0–59) | Validación en la app (`SurveyDraft.validateControl`) y en el servidor; `CHECK` en MySQL | 7 pruebas unitarias RF3 (VM de Dart); backend: «RF3/RF4»; prueba de humo: horas = 25 rechazadas | Capturas de mensajes de validación |
| RF4 | 12 ítems Likert en 4 dimensiones; sin envío incompleto | App: secciones con resaltado de faltantes y revisión final; servidor: exactamente una respuesta 1–5 por ítem vigente | Pruebas de contrato (12 ítems, 4 × 3); backend; prueba de humo: envío con un ítem vacío rechazado | Capturas |
| RF5 | Almacenamiento en MySQL, 100 % y sin duplicados | Transacción + `FOR UPDATE` + UUID idempotente + únicos | Backend: «RF5/RF6» y concurrencia; prueba de humo: reintento = mismo comprobante, segundo envío = 409 | 30 envíos del piloto contrastados con la BD (consulta SQL) |
| RF6 | Puntaje por dimensión 3–15, sin puntaje global | Vista `v_puntajes_dimension` | Backend: puntajes verificados contra cálculo manual | Recalcular en Excel los 30 registros del piloto |
| RF7 | Importación de PPS y TAA vinculados por código | Validar → aplicar; rechazos con motivo; plantilla con códigos | Backend «RF7»: 7 filas (2 válidas, 5 rechazadas), XLSX, PPS por créditos, TAA | Reporte de emparejamiento con el archivo real de Registros Académicos |
| RF8 | Descriptivos y rho de Spearman de las 8 relaciones = SPSS v26 (3 decimales) | `AnalysisService` + `Stats/*`; sintaxis `.sps` | Backend; `tests/verificar_estadistica.py`: rho, p, Holm, parciales, descriptivos y Shapiro-Wilk **coinciden con SciPy** (datos TST de demostración) | Comparación con SPSS v26 sobre los datos del piloto |
| RF9 | SUS (Brooke) y tiempo de llenado en el piloto | Vista `v_sus`; tiempo = servidor (entrega del cuestionario → envío) | Backend «RF9»; prueba de humo (SUS incluida para PIL) | SUS ≥ 68 y tiempo ≤ 15 min con los 30 del piloto |
| RF10 | Exportación a Excel/CSV; base sin nombres, correos ni documentos | CSV, XLSX, sintaxis SPSS, diccionario | Backend: la exportación no contiene nombres/DNI/correos; XLSX válido | Importar en SPSS y captura del esquema de la BD |

## 7.2 Registro de pruebas ejecutadas (13-11-2026)

| # | Prueba | Herramienta | Resultado |
|---|---|---|---|
| 1 | Sintaxis de todos los archivos PHP | `php -l` (PHP 8.3.6) | Sin errores |
| 2 | Integración del backend: salud, roles, padrón, PIN, periodos, RF1–RF10, concurrencia, retiro, importación, análisis, exportación, V de Aiken, versionado, CORS, inyección SQL, bitácora | `backend/tests/ejecutar_pruebas.sh` contra MySQL 8 y servidor PHP | **118 aprobadas, 0 fallidas** |
| 3 | Verificación estadística independiente (150 registros TST) | `verificar_estadistica.py` (SciPy/NumPy/pandas) | **Todo coincide** (8 rho y p, Holm, parciales, descriptivos, Shapiro-Wilk) |
| 4 | Análisis estático de la app (tipos, nulos, API de Flutter, lints) | `dart analyze` con Dart 3.14 contra el código fuente de **Flutter 3.44.8** y `flutter_lints` | **0 incidencias** (`lib/`, `test/`, `tool/`) |
| 5 | Pruebas unitarias de la app: contrato con respuestas reales de la API, validaciones RF3, armado del envío, serialización del borrador, UUID, cliente HTTP, formatos | VM de Dart (las mismas pruebas de `test/unit/`) | **28 aprobadas, 0 fallidas** |
| 6 | Prueba de humo de extremo a extremo con el código de la app contra la API y MySQL reales (2 credenciales piloto) | `tool/prueba_humo_api.dart` | **17/17 verificaciones** |
| 7 | Importación de `raio_instalacion_completa.sql` en una base vacía y estado de migraciones | MySQL 8 + `bin/migrate.php --estado` | 22 tablas, 4 vistas, 22 ítems; migraciones reconocidas |
| 8 | Configuración de Docker Compose local y producción (puertos, HTTPS, variables) | `docker compose config` | Válida |
| 9 | Revisión visual del panel de administración (escritorio y móvil) | Chrome sin interfaz (Playwright) | Sin errores de consola |

**Corrección encontrada gracias a las pruebas:** el cliente HTTP de la app no recuperaba el código de error si el servidor enviaba texto con tildes sin `charset`; ahora decodifica UTF-8 de forma tolerante (prueba 5).

## 7.3 Pruebas preparadas que no pudieron ejecutarse en este entorno

| Prueba | Motivo | Cómo ejecutarla |
|---|---|---|
| Pruebas de widgets (`test/widget/`: Likert, portada, ingreso RF1, consentimiento RF2, flujo completo hasta el comprobante) | Requieren el motor de Flutter (`flutter_tester`), no disponible aquí | `cd app_flutter && flutter test` |
| Compilación del APK y de la versión web | Requiere Flutter + Android SDK | `tools\compilar_apk.bat produccion` o el flujo de GitHub Actions |
| Construcción y arranque de las imágenes Docker | No hay acceso al registro de imágenes | `docker compose … up -d --build` en su equipo o servidor |
| Pruebas en teléfonos reales, HTTPS con dominio real, SUS y tiempos del piloto, comparación con SPSS | Requieren el servidor desplegado y participantes | Protocolo del piloto (apartado 4.8) |

## 7.4 Separación de conceptos de calidad (apartado 10 del encargo)

1. **Calidad técnica del software:** pruebas 1–9, casos del Anexo 5 y SUS del piloto.
2. **Validez de contenido del instrumento:** V de Aiken con las fichas reales de los tres jueces (módulo «Validez»). *Aún sin datos: no se afirma validez.*
3. **Confiabilidad del instrumento:** alfa de Cronbach por dimensión con las 30 respuestas del piloto (módulo «Resultados»). *Aún sin datos: no se afirma confiabilidad.*
4. **Calidad de los datos recopilados:** consentimiento, validaciones, ausencia de duplicados, alertas de envíos rápidos o con patrón uniforme, criterios de eliminación y bitácora.
