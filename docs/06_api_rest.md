# 6. API REST · Referencia (v1)

**Base:** `https://SU-SERVIDOR/api/v1` · **Formato:** JSON UTF-8 · **Autenticación:** `Authorization: Bearer <token>` (token devuelto por `/participantes/acceso` o `/admin/acceso`).

## 6.1 Convenciones

Respuesta correcta:
```json
{ "ok": true, "data": { ... } }
```
Respuesta con error (siempre con un código estable para la app):
```json
{ "ok": false, "error": { "codigo": "VALIDACION", "mensaje": "El envío está incompleto…", "detalles": { "variables_control.edad": "…" } } }
```
Cabeceras útiles: `X-Raio-App-Version` (versión de la app, se registra en el consentimiento y el envío).

## 6.2 Endpoints (74)

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| `GET` | `/api/v1/salud` | Pública | Estado de la API y de la conexión a MySQL |
| `GET` | `/api/v1/estudio` | Pública | Información pública del estudio, periodos, consentimiento vigente y privacidad |
| `GET` | `/api/v1/setup/estado` | Pública | ¿Se puede crear la primera cuenta? |
| `POST` | `/api/v1/setup` | Pública | Crea la cuenta del investigador con SETUP_TOKEN (solo si no hay cuentas) |
| `POST` | `/api/v1/participantes/acceso` | Pública | RF1 · Ingreso con código + PIN → token de sesión |
| `POST` | `/api/v1/participantes/retiro` | Pública | Retiro de datos con código + PIN (sin sesión) |
| `GET` | `/api/v1/participantes/yo` | Participante | Datos del participante autenticado |
| `GET` | `/api/v1/participantes/consentimiento` | Participante | RF2 · Texto vigente (GET) / registrar aceptación (POST) |
| `POST` | `/api/v1/participantes/consentimiento` | Participante | RF2 · Texto vigente (GET) / registrar aceptación (POST) |
| `GET` | `/api/v1/participantes/cuestionario` | Participante | RF4 · Instrumento vigente, SUS (piloto) y catálogos; marca inicio del llenado |
| `POST` | `/api/v1/participantes/envio` | Participante | RF3–RF5 · Envío único e idempotente |
| `GET` | `/api/v1/participantes/comprobante` | Participante | Comprobante del envío |
| `POST` | `/api/v1/participantes/salir` | Participante | Revoca la sesión |
| `POST` | `/api/v1/admin/acceso` | Pública | Inicio de sesión del panel |
| `POST` | `/api/v1/admin/salir` | Panel (ambos roles) | Cierre de sesión |
| `GET` | `/api/v1/admin/yo` | Panel (ambos roles) | Usuario actual |
| `PUT` | `/api/v1/admin/yo/password` | Panel (ambos roles) | Cambiar contraseña |
| `GET` | `/api/v1/admin/usuarios` | Investigador | Listar / crear usuarios del panel |
| `POST` | `/api/v1/admin/usuarios` | Investigador | Listar / crear usuarios del panel |
| `PUT` | `/api/v1/admin/usuarios/{id}` | Investigador | Editar, activar o restablecer usuario |
| `GET` | `/api/v1/admin/dashboard` | Panel (ambos roles) | Indicadores de seguimiento |
| `GET` | `/api/v1/admin/participantes` | Panel (ambos roles) | Listado con filtros (grupo, estado, alertas, búsqueda) |
| `POST` | `/api/v1/admin/participantes/lote` | Panel (ambos roles) | Crear códigos EST/PIL (titulares o suplentes) |
| `POST` | `/api/v1/admin/participantes/pines` | Panel (ambos roles) | Generar PIN (por grupo o por ids) y datos de colillas |
| `GET` | `/api/v1/admin/participantes/{id}` | Panel (ambos roles) | Detalle e historial |
| `GET` | `/api/v1/admin/participantes/{id}/respuestas` | Investigador | Respuestas del participante |
| `POST` | `/api/v1/admin/participantes/{id}/desbloquear` | Panel (ambos roles) | Desbloquear tras intentos fallidos |
| `POST` | `/api/v1/admin/participantes/{id}/eliminar` | Investigador | Aplicar criterio de eliminación |
| `POST` | `/api/v1/admin/participantes/{id}/restaurar` | Investigador | Revertir eliminación |
| `POST` | `/api/v1/admin/participantes/{id}/retiro` | Investigador | Registrar retiro solicitado al investigador |
| `GET` | `/api/v1/admin/instrumentos` | Panel (ambos roles) | Instrumentos y versiones |
| `GET` | `/api/v1/admin/instrumentos/{id}` | Panel (ambos roles) | Ver / editar / eliminar borrador |
| `PUT` | `/api/v1/admin/instrumentos/{id}` | Panel (ambos roles) | Ver / editar / eliminar borrador |
| `DELETE` | `/api/v1/admin/instrumentos/{id}` | Investigador | Ver / editar / eliminar borrador |
| `POST` | `/api/v1/admin/instrumentos/{id}/version` | Panel (ambos roles) | Crear borrador clonando la versión vigente |
| `POST` | `/api/v1/admin/instrumentos/{id}/publicar` | Investigador | Publicar versión (archiva la anterior) |
| `PUT` | `/api/v1/admin/items/{id}` | Panel (ambos roles) | Editar ítem de un borrador |
| `GET` | `/api/v1/admin/consentimientos` | Panel (ambos roles) | Versiones del consentimiento |
| `POST` | `/api/v1/admin/consentimientos` | Investigador | Versiones del consentimiento |
| `PUT` | `/api/v1/admin/consentimientos/{id}` | Investigador | Editar borrador / marcar aprobado por el Comité |
| `POST` | `/api/v1/admin/consentimientos/{id}/publicar` | Investigador | Publicar consentimiento |
| `GET` | `/api/v1/admin/escuelas` | Panel (ambos roles) | Catálogo de escuelas |
| `POST` | `/api/v1/admin/escuelas` | Panel (ambos roles) | Catálogo de escuelas |
| `PUT` | `/api/v1/admin/escuelas/{id}` | Panel (ambos roles) | Editar escuela |
| `GET` | `/api/v1/admin/configuracion` | Panel (ambos roles) | Parámetros del estudio |
| `PUT` | `/api/v1/admin/configuracion` | Panel (ambos roles) | Parámetros del estudio |
| `GET` | `/api/v1/admin/bitacora` | Panel (ambos roles) | Registro de operaciones |
| `GET` | `/api/v1/admin/importaciones` | Investigador | Historial / validar archivo CSV o XLSX (RF7) |
| `GET` | `/api/v1/admin/importaciones/plantilla` | Investigador | Plantilla con los códigos elegibles |
| `POST` | `/api/v1/admin/importaciones` | Investigador | Historial / validar archivo CSV o XLSX (RF7) |
| `GET` | `/api/v1/admin/importaciones/{id}` | Investigador | Reporte de emparejamiento |
| `POST` | `/api/v1/admin/importaciones/{id}/aplicar` | Investigador | Aplicar importación validada |
| `POST` | `/api/v1/admin/importaciones/{id}/descartar` | Investigador | Descartar importación |
| `GET` | `/api/v1/admin/registros-academicos` | Investigador | PPS y TAA vinculados, con su `fuente` (`importacion_oficial` / `declaracion_estudiante`) |
| `GET` | `/api/v1/admin/exportar/asignaturas.csv` | Investigador | Detalle por asignatura (créditos, nota, condición, fuente) · v2.1 |
| `GET` | `/api/v1/admin/exportar/participantes.csv` | Investigador | Padrón de control sin datos personales · v2.1 |
| `GET` | `/api/v1/admin/respaldo.sql` | Investigador | Copia de seguridad completa de la base única · v2.1 |
| `GET` | `/api/v1/admin/analisis/descriptivos` | Investigador | Descriptivos, normalidad y frecuencias |
| `GET` | `/api/v1/admin/analisis/correlaciones` | Investigador | RF8 · 8 rho de Spearman, Holm, IC 95 %, parciales y decisión |
| `GET` | `/api/v1/admin/analisis/confiabilidad` | Investigador | Alfa de Cronbach por dimensión |
| `GET` | `/api/v1/admin/analisis/usabilidad` | Investigador | RF9 · SUS y tiempos del piloto |
| `GET` | `/api/v1/admin/analisis/dispersion` | Investigador | Pares para diagramas de dispersión |
| `GET` | `/api/v1/admin/validez/jueces` | Investigador | Jueces expertos |
| `POST` | `/api/v1/admin/validez/jueces` | Investigador | Jueces expertos |
| `DELETE` | `/api/v1/admin/validez/jueces/{id}` | Investigador | Eliminar juez |
| `GET` | `/api/v1/admin/validez/valoraciones` | Investigador | Fichas de valoración (1–4) |
| `PUT` | `/api/v1/admin/validez/valoraciones` | Investigador | Fichas de valoración (1–4) |
| `GET` | `/api/v1/admin/validez/aiken` | Investigador | V de Aiken e IC Score |
| `GET` | `/api/v1/admin/exportar/matriz.csv` | Investigador | RF10 · Matriz CSV |
| `GET` | `/api/v1/admin/exportar/matriz.xlsx` | Investigador | Libro de Excel |
| `GET` | `/api/v1/admin/exportar/sintaxis.sps` | Investigador | Sintaxis SPSS |
| `GET` | `/api/v1/admin/exportar/diccionario.csv` | Investigador | Diccionario de datos |
| `POST` | `/api/v1/admin/datos-prueba` | Investigador | Generar (POST) / eliminar (DELETE) datos ficticios TST- |
| `DELETE` | `/api/v1/admin/datos-prueba` | Investigador | Generar (POST) / eliminar (DELETE) datos ficticios TST- |

## 6.3 Flujo del participante (ejemplos reales)

**1. Ingreso** · `POST /participantes/acceso`
```json
{ "codigo": "EST-015", "pin": "482913" }
```
Respuesta `200`:
```json
{
  "token": "TOKEN-DE-PRUEBA",
  "expira_en": "2026-11-13T20:29:21-05:00",
  "participante": {
    "codigo": "PIL-001",
    "grupo": "piloto",
    "estado": "en_curso",
    "es_prueba": false,
    "aplica_sus": true
  },
  "consentimiento_otorgado": false
}
```

**2. Consentimiento** · `GET /participantes/consentimiento` → `{ id, version, titulo, texto, sha256, retiro_limite }`
`POST /participantes/consentimiento`
```json
{ "consentimiento_version_id": 1, "acepta_participar": true, "acepta_cruce_academico": true }
```
→ `201 { "aceptado_en": "2026-12-07 10:02:11.482" }`

**3. Cuestionario** · `GET /participantes/cuestionario` → `participante`, `iniciado_en`, `tiempo_estimado_min`, `variables_control` (escuelas, rangos de edad, categorías de tiempo), `cuestionario` (escala y 4 secciones de 3 ítems) y `sus` (solo piloto, si no `null`).

**4. Envío** · `POST /participantes/envio`
```json
{
  "envio_uuid": "0b5c3c1e-6a4e-4a8e-9f3e-2d1f7c9a1b22",
  "plataforma": "android",
  "variables_control": {
    "sexo": "femenino", "edad": 21, "escuela_id": 6, "ciclo": 7, "trabaja": false,
    "tiempo_consultado": true,
    "tiempo": {
      "academico": {"horas": 1, "minutos": 10}, "comunicacion": {"horas": 2, "minutos": 0},
      "redes_sociales": {"horas": 1, "minutos": 30}, "entretenimiento": {"horas": 0, "minutos": 45},
      "otros": {"horas": 0, "minutos": 20}
    }
  },
  "respuestas": [ {"item_id": 1, "valor": 4}, … 12 elementos … ],
  "sus": [ {"item_id": 13, "valor": 4}, … 10 elementos (solo piloto) … ]
}
```
Respuesta `201`: `{ "codigo": "EST-015", "registrado_en": "…", "duracion_seg": 512, "comprobante": "AB12C-D34EF", "repetido": false }`.
Si la red se corta y la app reintenta con el **mismo** `envio_uuid`, la API responde `200` con el mismo comprobante y `"repetido": true` (idempotencia). Un envío con otro UUID para un código ya completado devuelve `409 ENVIO_DUPLICADO`.

**5. Retiro** · `POST /participantes/retiro` `{ "codigo": "EST-015", "pin": "482913", "confirmar": true }` → `{ "estado": "retirado", "mensaje": "…" }`.

## 6.4 Códigos de error

| HTTP | Código | Significado |
|---|---|---|
| 400 | `JSON_INVALIDO` | Cuerpo no es JSON válido |
| 401 | `CREDENCIALES_INVALIDAS` | Usuario o contraseña del panel incorrectos |
| 401 | `PIN_INCORRECTO` | «El PIN ingresado no coincide con la colilla» (`detalles.intentos_restantes`) |
| 404 | `CODIGO_NO_EXISTE` | «El código de participante no existe» |
| 401 | `NO_AUTENTICADO` / `TOKEN_INVALIDO` / `SESION_EXPIRADA` | Falta token, es inválido o venció |
| 403 | `FUERA_DE_PERIODO` | Fuera de la ventana de recolección (`detalles.inicio`, `detalles.fin`). Código del estudio principal en periodo piloto: «Este código corresponde al estudio principal y aún no está habilitado en periodo piloto» |
| 403 | `CONSENTIMIENTO_REQUERIDO` | Se pidió el cuestionario sin consentimiento |
| 403 | `PARTICIPANTE_EXCLUIDO` | Código eliminado por un criterio de eliminación |
| 403 | `PLAZO_RETIRO_VENCIDO` | Pasó la fecha límite de retiro |
| 403 | `PROHIBIDO` | El rol no tiene permiso |
| 403 | `DATOS_PRUEBA_DESHABILITADOS` / `SETUP_NO_DISPONIBLE` | Función desactivada |
| 404 | `NO_ENCONTRADO` / `SIN_ENVIO` | Recurso inexistente |
| 409 | `CREDENCIAL_UTILIZADA` | El código ya completó el cuestionario |
| 409 | `ENVIO_DUPLICADO` | Segundo envío para el mismo código |
| 409 | `CONSENTIMIENTO_DESACTUALIZADO` | El texto cambió; debe leerse de nuevo |
| 409 | `ESTADO_NO_VALIDO`, `VERSION_NO_EDITABLE`, `BORRADOR_EXISTENTE`, `IMPORTACION_NO_PENDIENTE`, `IMPORTACION_DESACTUALIZADA`, `PERIODO_CAMBIADO`, `USUARIO_EXISTENTE`, `SIN_ESCUELAS` | Conflictos de estado en el panel |
| 410 | `PARTICIPANTE_RETIRADO` | El código fue retirado |
| 413 | `CUERPO_DEMASIADO_GRANDE` | Archivo o cuerpo excede el límite |
| 422 | `VALIDACION` | Datos fuera de rango o incompletos (`detalles` por campo) |
| 422 | `CONSENTIMIENTO_REQUERIDO` | No se aceptaron ambas declaraciones |
| 423 | `CODIGO_BLOQUEADO` / `CUENTA_BLOQUEADA` | Bloqueo temporal por intentos fallidos |
| 429 | `DEMASIADOS_INTENTOS` | Demasiados fallos desde la misma red |
| 503 | `INSTRUMENTO_NO_DISPONIBLE` / `CONSENTIMIENTO_NO_DISPONIBLE` | No hay versión vigente publicada |


## 6.5 Cambios de la versión 2.1

**`POST /participantes/academico`** (código + PIN + `asignaturas[]`, 1 a 15):
- `codigo_asignatura`: nombre o código de la asignatura (2–80 caracteres). Duplicados se detectan sin distinguir mayúsculas ni espacios → 422.
- `creditos` 0.5–12; `nota_final` 0–20; `condicion` solo se envía como `"retirado"`. Aprobado/desaprobado lo decide el servidor con `nota_minima_aprobatoria` (Configuración).
- 201 la primera vez, 200 al corregir (la bitácora guarda el valor anterior).
- 409 `REGISTRO_OFICIAL_EXISTENTE` si el investigador ya importó las actas de ese participante (el dato oficial nunca se sobrescribe desde la app).
- 403 `DECLARACION_DESHABILITADA` si `permitir_declaracion_academica = 0`.

**Informe del estudiante** (`/participantes/resultados` y respuesta de `/academico`):
```json
{
  "escala": [{"valor":1,"etiqueta":"Nunca"}, "…"],
  "dimensiones": [{"codigo":"D1","nombre":"Uso académico-técnico","puntaje":11,"min":3,"max":15,
                   "items":3,"promedio_item":3.67,"frecuencia_referencial":"Casi siempre"}],
  "tiempo_diario": {"consultado":true,"academico":90,"…":0,"total_min":380},
  "rendimiento_academico": {"registrado":true,"fuente":"declaracion_estudiante","editable":true,
     "asignaturas_matriculadas":3,"asignaturas_aprobadas":2,"asignaturas_desaprobadas":1,
     "creditos_total":12.0,"pps":15.0,"taa":66.67,"nota_minima_aprobatoria":10.5,"excluye_retiros":true,
     "asignaturas":[{"codigo_asignatura":"Cálculo I","creditos":4.0,"nota_final":15.0,"condicion":"aprobado"}]},
  "recomendaciones": [{"dimension":"…","tipo":"fortaleza|orientacion|alerta","titulo":"…","mensaje":"…"}],
  "aviso": "Este resumen describe tus propias respuestas…"
}
```
Se retiraron los niveles «Bajo/Medio/Alto» y «En riesgo / Regular / Bueno / Sobresaliente»: no están definidos por el instrumento ni por la tesis. `nivel` se conserva por compatibilidad y contiene la misma etiqueta de la escala que `frecuencia_referencial`.

**Matriz SPSS:** nuevas variables `CREDITOS` y `FUENTE_ACAD` (1 = actas oficiales, 2 = declaración del estudiante), al final de la matriz.
