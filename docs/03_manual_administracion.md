# 3. Manual de administración (panel web del investigador)

URL: `https://SU-SERVIDOR/admin/` (local: `http://localhost:8080/admin/` o `http://localhost/raio/admin/`).

## 3.1 Roles

| Rol | Puede | No puede |
|---|---|---|
| **Investigador** | Todo: participantes, PIN, cuestionario y consentimiento (publicar versiones), datos académicos, resultados, validez, exportación, usuarios, configuración. | — |
| **Administrador técnico** | Seguimiento, crear códigos y PIN, desbloquear códigos, borradores del instrumento, escuelas, configuración, bitácora. | Ver respuestas individuales o notas, importar PPS/TAA, ver análisis, exportar datos, publicar versiones. |

Ningún usuario del panel ve nombres ni DNI: la base solo contiene códigos seudonimizados. La **lista maestra** (código ↔ estudiante) se guarda fuera del sistema, cifrada, bajo custodia del investigador (apartado 4.7).

## 3.2 Primera configuración (antes del piloto)

1. **Configuración → Datos del estudio:** contacto del investigador (aparece en la app), lugar y semestre.
2. **Configuración → Muestra:** tamaño de muestra (344), piloto (30) y respuestas válidas requeridas. *Si el asesor aprueba un diseño censal, cambie estos valores aquí.*
3. **Configuración → Ventanas de recolección:** active «control de periodos» y registre las fechas del piloto, de la aplicación presencial (Tabla 2: 7–12/12/2026) y el límite de retiro (15/12/2026). Fuera de esas fechas la app responde «fuera de periodo».
4. **Configuración → Sistema:** pegue la URL de descarga del APK (genera el QR de las colillas) y **desactive «permitir datos de prueba»** antes de recolectar datos reales.
5. **Configuración → Académico:** confirme con Registros Académicos la **nota mínima aprobatoria** y si los **retiros formales** se excluyen del PPS y de la TAA (valores provisionales marcados «VERIFICAR»).
6. **Cuestionario y consentimiento:** cree una versión del consentimiento con el texto aprobado por el Comité de Ética, publíquela y márquela como **aprobada por el Comité**.
7. **Usuarios:** cree una cuenta de administrador técnico solo si alguien le ayudará; cambie su propia contraseña desde el menú de usuario.

## 3.3 Participantes, PIN y colillas (RF1)

1. **Participantes → Crear códigos:** grupo *Piloto* (PIL-001…PIL-030) o *Estudio* (EST-001…EST-344); para los suplentes del sorteo elija tipo *Suplente* (se numeran en orden).
2. **Generar PIN y colillas:** el sistema crea un PIN aleatorio de 6 dígitos por código y muestra la hoja de colillas lista para imprimir (código, PIN, QR de descarga y fecha límite de retiro). **El PIN solo se muestra una vez**: imprima en ese momento. En la base queda únicamente su hash.
3. Si un estudiante pierde la colilla antes de responder, abra su código en **Participantes** y use **«Nuevo PIN»**: se imprime una colilla nueva y el PIN anterior deja de funcionar.
4. Estados: *pendiente* → *en curso* (ingresó) → *completado* (envió) · *retirado* (pidió el retiro) · *eliminado* (aplicó un criterio de eliminación; puede restaurarse).
5. **Desbloquear:** tras 5 PIN incorrectos el código se bloquea 15 minutos; el investigador puede desbloquearlo.
6. **Criterio de eliminación (4.3.1):** marque *Eliminar* con el motivo (incompleto, inconsistente, sin acta) y active el siguiente suplente.

## 3.4 Protocolo en el aula (resumen)

1. Coordinar con la dirección de escuela; verificar conexión a Internet (o datos móviles).
2. Entregar consentimiento impreso + colilla; proyectar el QR o el enlace de descarga.
3. Leer las mismas instrucciones en todas las aulas; no sugerir respuestas.
4. Supervisar hasta el final; el estudiante verá un **número de comprobante** al terminar.
5. Revisar en **Seguimiento** que el código figure como *completado*.

## 3.5 Seguimiento

Indicadores en tiempo real: códigos creados, pendientes, en curso, completados, retirados y eliminados por grupo; avance frente a la muestra objetivo; distribución por escuela, ciclo y sexo; envíos por día; tiempo de llenado; y **alertas de calidad** (envíos más rápidos que el umbral configurado y patrón de respuesta uniforme). Las alertas **no eliminan** datos: indican qué casos revisar con los criterios de eliminación.

## 3.6 Datos académicos: PPS y TAA (RF7)

Fuente: actas oficiales del semestre 2026-II (ERP). Dos modos de importación (CSV o XLSX):

| Modo | Columnas | Cálculo |
|---|---|---|
| **Resumen** (recomendado; ficha del Anexo 3) | `codigo`, `asignaturas_matriculadas`, `asignaturas_aprobadas`, `pps`, `observacion` | PPS transcrito del ERP; **TAA = aprobadas ÷ matriculadas × 100** (columna calculada por la base). |
| **Detalle por asignatura** | `codigo`, `codigo_asignatura`, `creditos`, `nota_final`, `condicion` | **PPS = Σ(nota × créditos) ÷ Σ créditos**; TAA con los criterios configurados de aprobación y retiros. |

Procedimiento: **Descargar plantilla** (ya trae los códigos que completaron el cuestionario) → completar → **Validar archivo** → revisar el reporte de emparejamiento (filas válidas y rechazadas con su motivo: duplicado, código inexistente, no completó, PPS fuera de 0–20, aprobadas > matriculadas…) → **Aplicar**. Nada se guarda hasta aplicar; una importación aplicada no puede aplicarse dos veces. Solo se importan notas de participantes que completaron el cuestionario y aceptaron el cruce (minimización de datos).

## 3.7 Resultados (RF6, RF8, RF9)

- **Descriptivos** por dimensión (3–15 puntos), PPS, TAA, edad y tiempo de uso: n, media, DE, mediana, rango, asimetría, curtosis, **Shapiro-Wilk**; frecuencias y porcentajes por ítem.
- **Correlaciones:** rho de Spearman de las **8 relaciones** (4 dimensiones × PPS/TAA), p bilateral, **p ajustado de Holm**, IC 95 % y magnitud (Cohen). Decisión automática para HE1–HE4 y H0 general según la regla del apartado 4.6. Se presentan como **asociaciones**, nunca como causas.
- **Correlación parcial** controlando edad, ciclo, condición laboral y tiempo diario de uso.
- **Confiabilidad:** alfa de Cronbach por dimensión con los datos del piloto (criterio α ≥ 0.70) y correlación ítem-total.
- **Usabilidad:** SUS promedio (criterio ≥ 68) y tiempo de llenado (≤ 15 min) del piloto.
- Filtros: grupo (estudio/piloto) e «incluir registros TST» (solo demostración; desactivado por defecto).

> El software no elige entre Pearson y Spearman de forma automática: implementa la prueba que justifica la tesis (Spearman, 4.6) y muestra la normalidad para que el investigador la discuta. Para RF8 compare los coeficientes con SPSS v26 usando la sintaxis exportada.

## 3.8 Validez del instrumento (V de Aiken)

1. **Agregar juez** (código J1, J2, J3; grado y especialidad sin nombres).
2. **Calificar:** transcriba la ficha (1–4) de pertinencia, relevancia y claridad por ítem y ronda.
3. El sistema calcula **V = S / [n(c − 1)]** y el **IC Score 95 %** (Penfield y Giacobbi, 2004); un ítem es válido si V ≥ 0.80 en los tres criterios y el límite inferior > 0.50.
4. Si un ítem se reformula: **Cuestionario → Crear versión en borrador** (1.1), editar, y **publicar**. La versión anterior queda archivada y las respuestas previas siguen ligadas a ella.

## 3.9 Exportación (RF10)

| Archivo | Uso |
|---|---|
| `matriz.csv` | Una fila por participante, valores numéricos, separador coma y punto decimal. |
| `sintaxis.sps` | Abre la matriz en SPSS con etiquetas de variables y valores, y ejecuta descriptivos, normalidad, NONPAR CORR, RELIABILITY y correlaciones parciales. |
| `matriz.xlsx` | Libro con datos, diccionario y correlaciones con Holm. |
| `diccionario.csv` | Nombre, etiqueta, tipo, formato SPSS y códigos de cada variable. |

La exportación no contiene nombres, DNI ni correos. Cada descarga queda registrada en la bitácora.

## 3.10 Retiro de datos

El estudiante puede retirarse desde la app con su colilla hasta la fecha límite. El investigador también puede registrar un retiro desde el panel (por ejemplo, si el estudiante lo solicita por correo). El retiro elimina respuestas, variables de control, consentimiento y datos académicos de ese código; el código queda como *retirado* para la trazabilidad del muestreo.

## 3.11 Bitácora y respaldos

La bitácora registra accesos al panel, creación de códigos, generación de PIN, cambios de configuración, publicaciones, importaciones, exportaciones y retiros (sin PIN, contraseñas ni respuestas). Haga **respaldos diarios** durante la recolección (`docker/respaldo.sh` o phpMyAdmin → Exportar) y guárdelos cifrados.

## 3.12 Lista de verificación previa a la recolección

- [ ] HTTPS activo y `/api/v1/salud` responde «conectada».
- [ ] Consentimiento aprobado por el Comité publicado y marcado.
- [ ] Instrumento en la versión validada (V de Aiken) publicado.
- [ ] Piloto completado: α por dimensión, SUS ≥ 68, tiempo ≤ 15 min, 100 % de casos de prueba del Anexo 5.
- [ ] «Permitir datos de prueba» desactivado y datos TST eliminados.
- [ ] Ventanas de recolección y límite de retiro configurados.
- [ ] Códigos EST y suplentes creados; colillas impresas.
- [ ] Respaldo automático programado.
