# 1. Informe de auditoría del proyecto RAIO original

**Objeto auditado:** `Raio_1.rar` → `Raio_proyecto_tesis/` (Flutter 3.44.8, `backend_api/api.php`, `backend_api/database.sql`).
**Referencia metodológica:** proyecto de tesis, tercera revisión (14-11-2026), apartados 3.3–4.8 y Anexos 1–5.
**Fecha:** 13-11-2026.

## 1.1 Resumen

El prototipo original tenía una interfaz trabajada y reproducía correctamente el texto de los 12 ítems, la escala Likert y la SUS. Sin embargo, **no podía usarse para recolectar datos reales**: no existía una arquitectura cliente-servidor con MySQL, las credenciales estaban escritas en el código, la información se guardaba en el teléfono y en una base Firebase pública, y la pantalla del investigador mostraba **resultados estadísticos fijos escritos en el código**, presentados como si fueran resultados del estudio.

Se conservó el contenido válido (ítems, escala, SUS, logotipo, iconos, nombre RAIO) y se reconstruyó la arquitectura completa.

## 1.2 Hallazgos

| N.° | Severidad | Hallazgo en el original | Riesgo | Corrección |
|---|---|---|---|---|
| H1 | **Crítica (integridad científica)** | `app_controller.dart` contenía ocho coeficientes de Spearman fijos (p. ej., ρ = 0.312, p = 0.008) y `importarDatosSimulados()` marcaba los registros como importados sin datos. | Presentar resultados inexistentes como hallazgos de la tesis. | Eliminado. Todo análisis se calcula en el servidor con los datos almacenados; los datos de demostración se generan con prefijo `TST-`, se marcan `es_prueba = 1` y se excluyen del análisis salvo que se pidan explícitamente. |
| H2 | **Crítica (seguridad)** | Contraseñas del administrador y del investigador escritas en `login_screen.dart`, `admin_screen.dart` y `api.php`. | Cualquiera que descompile el APK obtiene acceso. | Cuentas en MySQL con hash Argon2id/bcrypt, política de contraseñas, bloqueo por intentos, sesiones con token aleatorio guardado como hash y roles. **No reutilice las contraseñas antiguas: ya están expuestas.** |
| H3 | **Crítica (protección de datos)** | Respuestas enviadas a Firebase Realtime Database (`raio-ed70a`) mediante REST sin autenticación. | Lectura/escritura pública de los datos; incumple la confidencialidad ofrecida en el consentimiento y la Ley N.° 29733. | Flujo Flutter → API PHP → MySQL; la app nunca toca la base. Retire o cierre las reglas de esa base Firebase. |
| H4 | Alta | El estudiante «reclamaba» un código EST creando su propia contraseña. | Suplantación: cualquiera podía tomar un código libre. | Código seudonimizado + PIN de 6 dígitos generado por el investigador, guardado como hash, de un solo uso (RF1). |
| H5 | Alta | Envíos duplicados controlados solo en el teléfono. | Duplicados o pérdidas al reinstalar o cambiar de equipo. | Control en el servidor: estado del participante, bloqueo de fila (`FOR UPDATE`) y clave de idempotencia UUID por envío (RF5). |
| H6 | Alta | El `AndroidManifest.xml` principal no declaraba `INTERNET` (solo los de depuración). | El APK *release* no podía conectarse a ningún servidor. | Permiso añadido; tráfico HTTP sin cifrar bloqueado en *release* salvo compilación explícita para red local. |
| H7 | Alta | `database.sql` (10 tablas) no correspondía con lo que usaba la app; sin claves foráneas completas, sin versionado del instrumento, sin consentimiento con fecha. | La base no servía como fuente de datos de la tesis. | Esquema nuevo normalizado (22 tablas + 4 vistas), migraciones reproducibles, restricciones `CHECK`, índices y columnas generadas (TAA, tiempo total). |
| H8 | Media | Sin consentimiento registrado en el servidor. | No se puede demostrar RF2. | Tabla `consentimientos` con versión del texto (hash SHA-256), fecha-hora y aceptación de ambas declaraciones; sin consentimiento la API no entrega los ítems. |
| H9 | Media | PPS y TAA no tenían un mecanismo de importación validado. | Riesgo de cruces erróneos de código y notas fuera de rango. | Importación CSV/XLSX en dos pasos (validar → aplicar), rechazo de duplicados, inexistentes, fuera de rango y aprobadas > matriculadas (RF7). |
| H10 | Media | `applicationId` genérico (`pe.edu.utea.proyecto_tesis_v2`), firma con clave de depuración. | Instalaciones confusas; no apto para distribución. | `pe.edu.utea.raio`, nombre «RAIO», firma *release* mediante `key.properties` (no versionado). |
| H11 | Baja | Carpetas `build/`, `.dart_tool/`, `.idea/`, `local.properties` dentro del RAR (≈1 GB). | Paquete pesado y rutas de otra PC. | Excluidas del paquete final. |

## 1.3 Inconsistencias metodológicas detectadas (para resolver con el asesor)

| N.° | Inconsistencia | Dónde | Decisión tomada en el software |
|---|---|---|---|
| M1 | Las instrucciones de desarrollo describen ~60 estudiantes de VI–X ciclo de Ing. de Sistemas con muestra **censal** y un mínimo de **52** respuestas; la tercera revisión de la tesis define **N ≈ 3 200** de todas las escuelas, **n = 344** por Cochran, **muestreo aleatorio simple** con suplentes y piloto de 30. | Apartados 4.3.1–4.3.3 vs. encargo | Se siguió **la tesis** (documento más reciente). El tamaño objetivo y el mínimo de respuestas válidas son **parámetros editables** en Configuración (hoy 344/344). Si el asesor aprueba el diseño censal, basta cambiar esos valores y generar códigos EST-001…EST-060. |
| M2 | Recolección del 1 al 11 de diciembre (encargo) frente al 7 al 12 de diciembre (Tabla 2 de la tesis). | Cronograma | Configurado 07/12–12/12/2026 (tesis); editable. |
| M3 | El Anexo 3 presenta los ítems intercalados en la versión impresa y por dimensión en la app. | Anexo 3 | La app muestra 4 secciones neutras («Sección 1 de 4») **sin el nombre de la dimensión**, para no inducir respuestas; la clave de corrección (`orden_impreso`) se conserva en la base. |
| M4 | Nota mínima aprobatoria y tratamiento de retiros para PPS/TAA no están definidos con el reglamento. | Ficha de análisis documental | Valor provisional 10.50 y exclusión de retiros formales, marcados «VERIFICAR» en Configuración. En el modo «resumen» se transcribe el PPS oficial del ERP, como indica la ficha. |
| M5 | Con solo Android, los estudiantes con iPhone no podrían participar (sesgo de selección en un muestreo aleatorio). | 4.3.3 | Se preparó la **versión web** de la misma app (servida en `/app/`) para teléfonos iPhone u otros. |
| M6 | La validez (V de Aiken) y la confiabilidad (α) todavía no tienen datos. | 4.5 | La plataforma las calcula cuando se registran las fichas de los jueces y las respuestas del piloto; **no afirma validez ni confiabilidad** mientras no existan esos datos. |

## 1.4 Qué se conservó, corrigió o rehízo

- **Conservado:** nombre RAIO, logotipo e íconos, texto de los 12 ítems y de la SUS, escala Likert de 5 puntos, categorías de tiempo de uso, fórmula SUS de Brooke.
- **Corregido:** manifiesto Android, identificador de la app, nombres visibles, firma de la versión de distribución.
- **Reconstruido:** backend (PHP 8.3), base de datos MySQL, panel de administración web, flujo del estudiante en Flutter, análisis estadístico, exportación a SPSS/Excel, documentación y pruebas.
