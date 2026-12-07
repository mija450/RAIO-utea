# Protocolo Ético, Privacidad de Datos y Permisos de Android

## 1. Marco Normativo y Protección de Datos

El tratamiento de la información se rige por la **Ley N.° 29733** (*Ley de Protección de Datos Personales del Perú*) y su Reglamento (**Decreto Supremo N.° 016-2024-JUS**):

* **Seudonimización:** RAIO opera únicamente con códigos alfanuméricos (`PIL-001`–`PIL-030` en piloto; `EST-001` en adelante en muestra). No se recopilan ni almacenan nombres, apellidos, número de DNI ni correos institucionales en la base de datos del aplicativo.
* **Custodia y destrucción de tabla maestra:** La lista de vinculación para el envío de credenciales y atención de solicitudes de retiro se resguarda cifrada (`AES-256`) fuera del servidor web y se destruye al aprobarse el informe final.
* **Derecho de retiro:** Todo participante puede solicitar la eliminación de sus registros, sin expresión de causa, hasta el **15 de enero de 2027**.
* **Seguridad de transporte y credenciales:** Comunicación exclusiva sobre **HTTPS**, contraseñas administrativas cifradas con **Argon2id / Bcrypt** y control de vigencia temporal de códigos de acceso.

## 2. Permisos Declarados en la Aplicación Android

| Permiso Android | Tipo | Finalidad Específica en RAIO | Garantía de Privacidad |
| :--- | :---: | :--- | :--- |
| `android.permission.INTERNET` | Requerido | Enviar las respuestas del cuestionario y la declaración académica a la API REST sobre HTTPS. | Tráfico cifrado sin rastreadores publicitarios de terceros. |
| `android.permission.CAMERA` | Opcional | Escanear el código QR de acceso entregado al estudiante para evitar errores de digitación. | No captura ni almacena fotografías ni video. |
| `android.permission.PACKAGE_USAGE_STATS` | Estrictamente opcional | Obtener únicamente métricas agregadas de los últimos 7 días (promedio diario de pantalla, uso nocturno 22:00–06:00, desbloqueos y top 15 aplicaciones) para contrastar el tiempo estimado. | **No accede** a mensajes, llamadas, fotos, contactos, ubicación ni contenido de pantalla. Si el estudiante rechaza este permiso, participa exactamente igual. |
