# 2. Manual de instalación y despliegue

Requisitos del servidor: **PHP 8.1+** (recomendado 8.3) con `pdo_mysql`, `zip` y `mbstring`; **MySQL 8.0+** o **MariaDB 10.6+**; Apache con `mod_rewrite` (o Nginx). La API no usa Composer ni librerías externas.

Requisitos para compilar la app: **Flutter 3.44 o superior**, Android Studio (Android SDK) y Java 17.

---

## 1. Local con XAMPP (Windows) + teléfono Android físico

Estructura esperada (la misma de su equipo):
```
C:\xampp\htdocs\RAIO_v2.0.0\RAIO\
├── backend\          API REST + panel (backend\public\admin)
├── raio_appflutter\Raio\   app Flutter
└── admin\index.html  redirige al panel (el panel Flutter/Firebase antiguo fue retirado)
```

1. Instale XAMPP (PHP 8.2+) e inicie **Apache** y **MySQL**.
2. **Una sola base de datos:** en `http://localhost/phpmyadmin` cree la base `raio` (cotejamiento `utf8mb4_unicode_ci`) e importe `backend\database\raio_instalacion_completa.sql`.
   - **Si ya tenía datos** (instalación anterior, o la base del prototipo `raio_utea_2026`), NO importe nada: ejecute `tools\unificar_bd_xampp.bat --migrar`. Hace un respaldo verificado de todas las bases RAIO, aplica la migración 004 a `raio` sin borrar datos y le indica qué hacer con las bases antiguas (ver §1.1).
3. En `backend\`, copie `.env.example` como `.env` (si no existe) y complete `DB_NAME=raio`, `DB_USER`, `DB_PASS`, `APP_KEY` (64 caracteres: `C:\xampp\php\php.exe -r "echo bin2hex(random_bytes(32));"`) y `SETUP_TOKEN`.
4. Compruebe la API en el navegador de la PC: `http://localhost/RAIO_v2.0.0/RAIO/backend/public/api/v1/salud` → `"base_datos":"conectada"`.
5. Panel: `http://localhost/RAIO_v2.0.0/RAIO/` (o `.../backend/public/admin/`) → **Configuración inicial** con el `SETUP_TOKEN` → cree la cuenta del investigador. Luego borre `SETUP_TOKEN` del `.env`.
6. **Teléfono físico** (misma red Wi-Fi que la PC):
   - En la PC ejecute `ipconfig` y anote la **Dirección IPv4** (p. ej. `192.168.1.50`).
   - Permita **Apache HTTP Server** en el Firewall de Windows (redes privadas).
   - En el navegador del teléfono abra `http://192.168.1.50/RAIO_v2.0.0/RAIO/backend/public/api/v1/salud`: debe responder `conectada`.
   - En la app RAIO toque el indicador de conexión (arriba a la derecha) → escriba la IP → **Probar y guardar**. No use `localhost` ni `127.0.0.1`: en el teléfono apuntan al propio teléfono.
   - Si Apache usa otro puerto (p. ej. 8080), escríbalo en «Puerto».
7. **Emulador** de Android Studio: la PC es `10.0.2.2` (`config\local.json`).

### 1.1 Unificación de bases de datos (`bin/unificar_bd.php`)

| Comando | Qué hace |
|---|---|
| `php bin\unificar_bd.php` | Diagnóstico de solo lectura: base principal, migraciones pendientes, bases legadas y si contienen datos reales. |
| `php bin\unificar_bd.php --respaldar` | Respaldo SQL de cada base RAIO en `backend\storage\respaldos\FECHA\` + `manifiesto.json` (SHA-256 y filas por tabla). Cada respaldo se **verifica restaurándolo** en un esquema temporal y comparando el contenido tabla por tabla. |
| `php bin\unificar_bd.php --migrar` | Lo anterior + migraciones pendientes en `raio` + comprobación de que ninguna tabla perdió filas. Si una base legada tiene datos posiblemente reales, los exporta a CSV para revisión (no los inserta automáticamente). |
| `php bin\unificar_bd.php --retirar=raio_utea_2026 --confirmar` | Elimina una base legada **solo** si existe un respaldo verificado e íntegro de ella. |
| `php bin\unificar_bd.php --restaurar=ARCHIVO.sql --en=NUEVA_BASE` | Restaura un respaldo en una base nueva (nunca sobre `raio`). |

En XAMPP use `C:\xampp\php\php.exe` en lugar de `php`, o el lanzador `tools\unificar_bd_xampp.bat`. El panel también permite descargar un respaldo: **Configuración → Copia de seguridad**.

> Alternativa sin Apache (desarrollo): `cd backend` → `php -S 0.0.0.0:8080 -t public bin/servidor_local.php` → panel en `http://localhost:8080/admin/`.

## 2. Local con Docker

```bash
cp docker/.env.example docker/.env
# Complete: APP_KEY (openssl rand -hex 32), DB_PASS, MYSQL_ROOT_PASSWORD, SETUP_TOKEN
docker compose -f docker/docker-compose.yml --env-file docker/.env up -d --build
docker compose -f docker/docker-compose.yml --env-file docker/.env logs -f api
```
- Panel: `http://localhost:8080/admin/` · API: `http://localhost:8080/api/v1/salud`.
- El contenedor aplica las migraciones automáticamente al iniciar.
- Datos persistentes en los volúmenes `db_data` (MySQL) y `storage` (registros).

## 3. Servidor real (VPS) con dominio y HTTPS

Recomendado para la recolección: un VPS Linux (1 vCPU, 1–2 GB de RAM es suficiente para 344 participantes) con Docker.

1. Apunte un registro **DNS A** de su dominio (p. ej. `raio.sudominio.pe`) a la IP del servidor. Abra los puertos 80 y 443.
2. Instale Docker y copie el proyecto al servidor (`scp` o `git clone`).
3. `cp docker/.env.example docker/.env` y complete además:
   ```ini
   APP_ENV=production
   APP_DEBUG=false
   RAIO_DOMINIO=raio.sudominio.pe
   ACME_EMAIL=su-correo@utea.edu.pe
   ```
4. Levante todo:
   ```bash
   docker compose -f docker/docker-compose.yml -f docker/docker-compose.prod.yml --env-file docker/.env up -d --build
   ```
   Caddy obtiene y renueva el certificado HTTPS automáticamente; la API fuerza HTTPS (`FORCE_HTTPS=true`) y envía HSTS.
5. Verifique `https://raio.sudominio.pe/api/v1/salud` (`"https":true`) y cree la cuenta en `https://raio.sudominio.pe/admin/`.
6. Programe el respaldo diario (`crontab -e`):
   ```
   30 23 * * * cd /ruta/RAIO && bash docker/respaldo.sh >> respaldos/respaldo.log 2>&1
   ```
   Copie periódicamente la carpeta `respaldos/` fuera del servidor (unidad cifrada del investigador).

### 3.1 Hosting compartido (cPanel) como alternativa

> Evite los hostings **gratuitos**: muchos insertan una verificación JavaScript «anti-bots» que bloquea las solicitudes de una app móvil a la API, aunque el panel abra bien en el navegador. Use un VPS, el servidor de la universidad o un hosting de pago con SSL.

1. Cree la base y el usuario MySQL desde cPanel; importe `raio_instalacion_completa.sql` con phpMyAdmin.
2. Suba `backend/` (por ejemplo a `public_html/raio`). El `.htaccess` raíz redirige todo a `public/` y bloquea `src/`, `database/`, `.env`, etc.
3. Cree `.env` con los datos del hosting, `APP_ENV=production`, `FORCE_HTTPS=true`.
4. Active el certificado SSL gratuito (AutoSSL/Let's Encrypt) del hosting.
5. URL de la API para la app: `https://sudominio.pe/raio/api/v1`.

## 4. Compilar la app Flutter (APK)

Carpeta de la app: `raio_appflutter\Raio`. Requisitos: Flutter 3.44.x, Android Studio (Android SDK) y Java 17.

1. Edite el archivo de configuración del entorno (la URL se puede cambiar luego dentro de la app):
   - Teléfono en la misma Wi-Fi que XAMPP: `config\red_local.json` → `"RAIO_API_URL": "http://IP-DE-SU-PC/RAIO_v2.0.0/RAIO/backend/public"`.
   - Servidor con dominio: `config\produccion.json` → `"RAIO_API_URL": "https://raio.sudominio.pe/backend/public"` (o la ruta pública donde esté `backend/public`).
2. Compile:
   - `tools\compilar_apk.bat red_local` → APK de prueba que acepta HTTP en la red local.
   - `tools\compilar_apk.bat produccion` → APK que solo admite HTTPS (`-Praio.permitirHttp=false`).
   El script ejecuta `flutter pub get`, `flutter analyze`, `flutter test`, las pruebas unitarias del cliente (`dart run tool\pruebas_unitarias.dart`) y `flutter build apk --release`. El APK queda en `entregables\RAIO-2.1.0-<entorno>.apk`.
3. Firma: sin `android\key.properties` el APK se firma con la clave de depuración (válido para pruebas e instalación manual). Para publicar, cree un `.jks` y `android\key.properties` (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`). **Guarde el `.jks` y sus contraseñas.**
4. Instale el APK en el teléfono (permita «instalar apps de origen desconocido»), abra RAIO, toque el indicador de conexión y pruebe la IP.
5. Publique el APK y escriba su enlace en **Panel → Configuración → Enlace de descarga del APK**: se imprime como QR en las colillas.
6. Prueba de humo de extremo a extremo con el mismo cliente HTTP de la app, contra el servidor real y una base de **pruebas**:
   ```bash
   cd raio_appflutter/Raio
   dart run tool/prueba_humo_api.dart http://IP/RAIO_v2.0.0/RAIO/backend/public USUARIO_INVESTIGADOR CONTRASEÑA
   ```
   Crea códigos nuevos, responde, simula un corte de red, sincroniza, registra notas y verifica en el panel que no haya duplicados. **No la ejecute sobre la base real de la tesis.**

## 5. Actualizar una instalación

```bash
git pull                     # o copie los archivos nuevos (sin reemplazar .env)
php backend/bin/migrate.php  # XAMPP/hosting: aplica solo migraciones pendientes
docker compose -f docker/docker-compose.yml -f docker/docker-compose.prod.yml --env-file docker/.env up -d --build   # Docker
```
Haga un respaldo antes de cada actualización. Las migraciones nunca borran datos existentes.

## 6. Integración continua (opcional)

Suba el proyecto a un repositorio **privado** de GitHub. El flujo `.github/workflows/raio-ci.yml` ejecuta las 141 pruebas del backend con MySQL, `flutter analyze`, `flutter test` y compila el APK y la versión web como artefactos descargables. Defina la variable de repositorio `RAIO_API_URL` para que el APK apunte al servidor real.

## 7. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| `/api/v1/salud` devuelve 404 de Apache | `mod_rewrite` desactivado o `AllowOverride None` | Active `mod_rewrite` y `AllowOverride All` para la carpeta |
| «base_datos»: «error» | Credenciales `DB_*` | Revise `.env` y que el usuario tenga permisos sobre la base |
| La app dice «Sin conexión» en el teléfono | URL con `localhost`, firewall o HTTP en *release* | Use la IP de la PC o el dominio; en *release* use HTTPS o compile con `raio.permitirHttp=true` solo para red local |
| 401 en todas las rutas del panel tras iniciar sesión | El servidor elimina la cabecera `Authorization` | Ya contemplado en `.htaccess`; en Nginx agregue `fastcgi_param HTTP_AUTHORIZATION $http_authorization;` |
| «FUERA_DE_PERIODO» | Fechas de piloto/recolección | Panel → Configuración → Ventanas de recolección |
