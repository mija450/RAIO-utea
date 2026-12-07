# 5. Documentación técnica

## 5.1 Arquitectura

```
┌────────────────────────┐     HTTPS / JSON      ┌─────────────────────────────┐     PDO      ┌──────────────┐
│ App Flutter (Android,  │ ───────────────────▶ │ API REST PHP 8.3 (/api/v1)  │ ───────────▶ │  MySQL 8     │
│ versión web /app/)     │ ◀─────────────────── │  Router · Validator · Auth  │ ◀─────────── │  22 tablas   │
└────────────────────────┘   Bearer (sesión)    │  Servicios · Estadística    │              │  4 vistas    │
┌────────────────────────┐                      │  Exportación SPSS/XLSX      │              └──────────────┘
│ Panel web /admin/      │ ───────────────────▶ │  Bitácora                   │
│ (HTML + JS sin build)  │                      └─────────────────────────────┘
└────────────────────────┘
```

- **Sin dependencias externas en el backend** (no requiere Composer): menos superficie de ataque y despliegue en cualquier hosting con PHP 8.1+.
- La app y el panel **nunca acceden a MySQL**: toda operación pasa por la API, que valida de nuevo cada dato.
- Estado del cliente: `SurveyController` (`ChangeNotifier`) expuesto con `InheritedNotifier`; persistencia local mínima (`shared_preferences`) solo para el borrador y la URL del servidor.

### Estructura del backend

```
backend/
├── public/            raíz web: index.php (controlador frontal), admin/ (panel), app/ (versión web)
├── src/Core/          Router, Request, Response, Validator, Database (PDO), Security, Env, Audit, Logger
├── src/Controllers/   Public, Participante, AdminAuth, Dashboard, ParticipantesAdmin, Catalogo, Importacion, Analisis, Export
├── src/Services/      Auth, Config, Instrument, AcademicImport, SpreadsheetReader, Analysis, Export, XlsxWriter, TestData
├── src/Stats/         Descriptive, Distributions, Correlation, ShapiroWilk, Reliability, Matrix
├── database/          migrations/001–003 y raio_instalacion_completa.sql
├── bin/               migrate.php, crear_usuario.php, servidor_local.php
└── tests/             integracion.php (141 casos), ejecutar_pruebas.sh, verificar_estadistica.py
```

### Estructura de la app Flutter (v2.1)

```
raio_appflutter/Raio/
├── lib/
│   ├── main.dart                     arranque, tema claro/oscuro
│   ├── config/app_config.dart        URL por --dart-define (RAIO_API_URL), versión
│   ├── models/raio_models.dart       contrato de la API (Dart puro): instrumento, sesión, consentimiento, PPS/TAA
│   ├── services/
│   │   ├── raio_api_client.dart      cliente HTTP (Dart puro, probado en la VM): errores, cola offline, borrador
│   │   ├── raio_store.dart           interfaz de almacenamiento (memoria para pruebas)
│   │   └── raio_api_service.dart     cliente + SharedPreferences (lo usan las pantallas)
│   ├── screens/                      splash, home, conexion, cuestionario_flow, resultados, registro_academico, estudio
│   ├── theme/raio_theme.dart         paleta RAIO, logotipos RAIO y UTEA
│   └── widgets/                      raio_ui (componentes), raio_charts, raio_animated_bg
├── config/                           local.json · red_local.json · produccion.json
├── tool/                             pruebas_unitarias.dart · prueba_humo_api.dart (E2E contra el servidor real)
├── test/                             modelos_test.dart (flutter test)
└── _legado_no_compila/               prototipo anterior retirado de lib/ (ver LEEME.md)
```

La app **no** contiene ítems, escalas ni escuelas escritos en el código: todo se descarga
del instrumento vigente del servidor; sin red solo se usa la última copia descargada del
mismo servidor. Tampoco contiene contraseñas ni datos de conexión a MySQL.

## 5.2 Base de datos

Diagrama completo: `docs/diagramas/raio_er.png` (y `.svg`, `.dot`).

| Grupo | Tablas | Relaciones principales |
|---|---|---|
| Instrumento | `instrumentos`, `dimensiones`, `items`, `opciones_escala` | Un instrumento versionado (USO_MOVIL, SUS) tiene dimensiones, ítems y escala. Solo una versión vigente por código (columna generada única). |
| Participación | `participantes`, `consentimiento_versiones`, `consentimientos`, `variables_control`, `escuelas`, `envios`, `respuestas` | Un participante tiene 0–1 consentimiento, 0–1 registro de variables de control y 0–2 envíos (USO_MOVIL y SUS del piloto); cada envío tiene una respuesta por ítem (PK compuesta envío + ítem). |
| Variable 2 | `importaciones`, `registros_academicos`, `asignaturas_cursadas` | Un participante tiene 0–1 registro académico por periodo; el registro proviene de una importación auditada y opcionalmente del detalle por asignatura. |
| Validez | `jueces_expertos`, `valoraciones_expertos` | Valoración por juez × ítem × criterio × ronda. |
| Sistema | `usuarios_admin`, `sesiones`, `intentos_acceso`, `bitacora`, `configuracion`, `schema_migraciones` | Sesiones de panel o de participante (token guardado como SHA-256). |

**Vistas:** `v_puntajes_dimension` (puntaje 3–15 por dimensión, sin puntaje global), `v_items_uso_movil`, `v_sus` (puntaje 0–100 de Brooke), `v_matriz_analisis` (una fila por participante para el análisis y la exportación).

**Integridad:** claves foráneas con `ON DELETE` coherente, `CHECK` de rangos (Likert 1–5, edad, PPS 0–20, horas/minutos, aprobadas ≤ matriculadas), únicos (código, uuid de envío, una respuesta por ítem), columnas generadas para TAA y tiempo total. Todo en `utf8mb4`. (Los límites de edad editables en Configuración deben quedar dentro de 16–70, el rango del `CHECK`.)

**Minimización (Ley N.° 29733):** no hay columnas para nombre, DNI, correo ni teléfono; la IP se guarda solo como HMAC para frenar abusos; el PIN y las contraseñas, como hash.

## 5.3 Seguridad

| Medida | Implementación |
|---|---|
| Transporte | HTTPS obligatorio en producción (`FORCE_HTTPS`, HSTS); Android bloquea HTTP sin cifrar en *release*. |
| Credenciales | Contraseñas y PIN con `password_hash` (Argon2id si está disponible, si no bcrypt); comparación en tiempo constante; PIN de 6 dígitos con `random_int`. |
| Fuerza bruta | 5 PIN fallidos → bloqueo de 15 min por código; límite por red (HMAC de IP) configurable; bloqueo de cuentas del panel. |
| Sesiones | Token aleatorio de 256 bits, guardado como SHA-256, con expiración, revocación al salir y una sola sesión activa por participante. |
| Autorización | Roles `investigador` / `admin` por ruta; el participante solo accede a sus propios datos. |
| Inyección SQL | Consultas preparadas en todo el código; prueba automatizada de intento de inyección. |
| Validación | Doble: en la app (experiencia de usuario) y en el servidor (autoridad). Archivos importados: extensión, tamaño, tipo y columnas obligatorias. |
| CORS | Lista blanca `CORS_ALLOWED_ORIGINS`; la app Android y la versión web servida en `/app/` no lo necesitan. |
| Idempotencia | UUID v4 por envío + bloqueo de fila: sin duplicados aunque la red se corte. |
| Trazabilidad | Bitácora de operaciones; versiones del instrumento y del consentimiento con hash SHA-256 del texto. |
| Secretos | Solo en `.env` / variables de entorno; `.env.example` sin valores. |

## 5.4 Cálculos

- **Puntaje por dimensión (RF6):** suma de 3 ítems (3–15). No se calcula un puntaje global.
- **SUS (RF9):** impares (x − 1), pares (5 − x), suma × 2.5 → 0–100 (Brooke, 1996).
- **Tiempo de llenado:** marca del servidor al entregar el cuestionario hasta el registro del envío.
- **PPS:** modo resumen = valor oficial del ERP; modo detalle = Σ(nota × créditos) / Σ créditos, excluye retiros formales si así se configura.
- **TAA:** aprobadas ÷ matriculadas × 100 (columna generada en MySQL).
- **Correlaciones (RF8):** Spearman con rangos promedio para empates; p bilateral por t con n − 2 gl; IC 95 % por transformación de Fisher; corrección de Holm sobre las 8 pruebas; correlación parcial de rangos con 4 controles; Shapiro-Wilk (algoritmo de Royston). Verificado contra SciPy (`tests/verificar_estadistica.py`).
- **Alfa de Cronbach** por dimensión y correlación ítem-total corregida.
- **V de Aiken** = S / [n(c − 1)] con IC Score (Penfield y Giacobbi, 2004).

## 5.5 Configuración por entornos

| Componente | Local | Producción |
|---|---|---|
| API | `.env` (`APP_ENV=local`) o `docker/.env` | Variables de entorno; `APP_ENV=production`, `APP_DEBUG=false`, `FORCE_HTTPS=true` |
| App | `--dart-define-from-file=config/local.json` | `--dart-define-from-file=config/produccion.json` |

La app no necesita editar código para cambiar de servidor. En compilaciones de desarrollo, mantener presionado el logotipo de la portada abre la pantalla técnica para cambiar la URL (desactivada en producción).

## 5.6 Decisiones de diseño de la app

- **Neutralidad del instrumento:** las secciones se titulan «Sección n de 4» (sin el nombre de la dimensión) y la escala usa el mismo color para todas las opciones, sin íconos que sugieran respuestas deseables.
- **Sin cronómetro visible:** el tiempo se registra en el servidor sin presionar al estudiante.
- **Accesibilidad:** áreas táctiles ≥ 48 px, etiquetas semánticas para lectores de pantalla, contraste AA, escalado de texto entre 90 % y 130 %.
- **Tipografía:** Manrope (licencia SIL OFL, incluida en `assets/fonts/OFL.txt`).
