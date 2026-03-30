# MongoDB + mongo-express (Docker Compose)

Stack local con **MongoDB** y **mongo-express** para desarrollo y pruebas. Funciona igual en **Windows**, **macOS** y **Linux** mientras tengas Docker.

## Inicio rápido

1. Clona el repositorio y entra en la carpeta del proyecto.
2. Copia la plantilla de variables: `cp .env.example .env` (en Windows PowerShell: `Copy-Item .env.example .env`).
3. Arranca los contenedores: `docker compose up -d`.
4. Comprueba que `myDB` esté `healthy`: `docker compose ps`.
5. Conecta con **MongoDB Compass** o **TablePlus** usando la [URI de conexión](#uri-de-conexión-recomendada) (ajusta usuario y contraseña si cambiaste el `.env`).

## Tabla de contenidos

- [Requisitos](#requisitos)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Configuración (.env)](#configuración-env)
- [Servicios](#servicios)
- [Levantar el entorno (Docker)](#levantar-el-entorno-docker)
- [Conexión desde tu equipo](#conexión-desde-tu-equipo)
  - [URI de conexión recomendada](#uri-de-conexión-recomendada)
  - [Parámetros equivalentes](#parámetros-equivalentes)
  - [MongoDB Compass](#mongodb-compass)
  - [TablePlus](#tableplus)
  - [mongo-express (navegador)](#mongo-express-navegador)
- [Comandos útiles](#comandos-útiles)
- [MongoDB sin Docker (opcional)](#mongodb-sin-docker-opcional)
- [Solución de problemas](#solución-de-problemas)
- [Licencia y autor](#licencia-y-autor)

## Requisitos

- [Docker](https://docs.docker.com/get-docker/) en ejecución (Docker Desktop en Windows/macOS; Docker Engine en Linux).
- [Docker Compose v2](https://docs.docker.com/compose/): `docker compose version`.

## Estructura del proyecto

```text
MongoDB/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

Tras el primer `docker compose up -d`, Docker crea volúmenes nombrados, por ejemplo `<nombre_proyecto>_mongo_data` (datos en `/data/db`) y `<nombre_proyecto>_mongo_config` (configuración en `/data/configdb`, para evitar un volumen anónimo extra de la imagen oficial).

## Configuración (.env)

Crea un `.env` en la raíz a partir de la plantilla (el archivo local no se versiona: `.gitignore`):

```bash
cp .env.example .env
```

```powershell
Copy-Item .env.example .env
```

Variables principales:

| Variable | Descripción |
|----------|-------------|
| `MONGO_PORT` | Puerto publicado en tu máquina (por defecto `27017`). |
| `MONGO_ROOT_USERNAME` / `MONGO_ROOT_PASSWORD` | Usuario administrador de MongoDB (Compass, TablePlus, drivers). |
| `MONGO_INITDB_DATABASE` | Base creada en el **primer** arranque con volumen vacío; si cambias el nombre, tras un `docker compose down -v` se vuelve a inicializar. |
| `MONGO_EXPRESS_PORT` | Puerto web de mongo-express (por defecto `8082`). |
| `MONGO_EXPRESS_USER` / `MONGO_EXPRESS_PASSWORD` | Login HTTP del panel web (Basic Auth), independiente del usuario de MongoDB. |

Si no existe `.env`, Compose usa los valores por defecto definidos en `docker-compose.yml`.

## Servicios

| Servicio | Descripción |
|----------|-------------|
| `myDB` | MongoDB (`mongo`), puerto `${MONGO_PORT}` → `27017`, volúmenes `mongo_data` y `mongo_config`, healthcheck con `mongosh`. |
| `mongoExpress` | Panel web (`mongo-express`), puerto `${MONGO_EXPRESS_PORT}` → `8081` interno; espera a que `myDB` esté sano. |

Red Docker: **`course_net`**. Desde aplicaciones en tu PC el host es **`localhost`** (o `127.0.0.1`), no el nombre del servicio. El servicio `myDB` tiene alias de red **`mongo`** para compatibilidad con el script de arranque de mongo-express.

## Levantar el entorno (Docker)

```bash
cd /ruta/al/clon/MongoDB
docker compose up -d
docker compose ps
```

En Windows (ajusta la ruta):

```powershell
cd "C:\ruta\al\clon\MongoDB"
docker compose up -d
```

Deberías ver **`myDB`** en estado **`healthy`** y **`mongoExpress`** en ejecución.

## Conexión desde tu equipo

Usa los valores de tu `.env`. Los defaults del compose coinciden con `root` / `root` si no personalizas nada.

### URI de conexión recomendada

Cadena probada con **MongoDB Compass** y **TablePlus** (usuario `root`, contraseña `root`, puerto `27017`, autenticación contra `admin`):

```text
mongodb://root:root@localhost:27017/?authSource=admin
```

Si cambiaste credenciales o puerto en `.env`, sustituye en la URI:

```text
mongodb://MONGO_ROOT_USERNAME:MONGO_ROOT_PASSWORD@localhost:MONGO_PORT/?authSource=admin
```

- `authSource=admin` es necesario para el usuario root creado por la imagen oficial.
- Si la contraseña incluye caracteres reservados en URI (`@`, `:`, `#`, `/`, etc.), codifícalos (por ejemplo `@` → `%40`).

Opcional: fijar base por defecto al abrir la sesión (sustituye por tu `MONGO_INITDB_DATABASE`):

```text
mongodb://root:root@localhost:27017/mongodb?authSource=admin
```

### Parámetros equivalentes

| Campo | Valor |
|--------|--------|
| Host | `localhost` o `127.0.0.1` |
| Puerto | `MONGO_PORT` (p. ej. `27017`) |
| Usuario | `MONGO_ROOT_USERNAME` |
| Contraseña | `MONGO_ROOT_PASSWORD` |
| Base de autenticación | `admin` |

### MongoDB Compass

1. Instala [MongoDB Compass](https://www.mongodb.com/products/compass).
2. **New connection** → pega la [URI recomendada](#uri-de-conexión-recomendada) → **Connect**.

También puedes usar el formulario: hostname `localhost`, puerto según `.env`, usuario/contraseña del `.env`, **Authentication Database** `admin`, sin TLS para local.

### TablePlus

1. Nueva conexión → **MongoDB**.
2. **Over SSH:** desactivado (conexión directa a Docker en tu máquina).
3. **SSL mode:** **NO SSL**.
4. En **URL** pega la **URI completa** (en este modo TablePlus suele deshabilitar host/puerto/usuario sueltos; la URI lo lleva todo). Usa la misma cadena que en [URI de conexión recomendada](#uri-de-conexión-recomendada).

### mongo-express (navegador)

- Abre `http://localhost:<MONGO_EXPRESS_PORT>` (por defecto `8082`).
- Autenticación **HTTP** (Basic Auth): `MONGO_EXPRESS_USER` y `MONGO_EXPRESS_PASSWORD` del `.env`.
- No confundir con la URI `mongodb://...` de Compass/TablePlus.

## Comandos útiles

```bash
docker compose down
docker compose restart
docker compose logs -f myDB
docker compose logs -f mongoExpress

docker compose exec myDB mongosh -u root -p --authenticationDatabase admin

# Elimina contenedores y volumen de datos del proyecto (borra las bases)
docker compose down -v
```

## MongoDB sin Docker (opcional)

Instalación nativa: [MongoDB Manual — Install](https://www.mongodb.com/docs/manual/installation/).

- **Windows:** instalador o `winget install MongoDB.Server`; servicio en `services.msc`.
- **macOS:** `brew tap mongodb/brew` y `brew install mongodb-community@7.0` (o la versión que necesites).
- **Linux (Debian/Ubuntu):** paquete `mongodb-org` según la [documentación oficial](https://www.mongodb.com/docs/manual/administration/install-on-linux/).

Si ya usas este proyecto con Docker, normalmente no necesitas MongoDB instalado en el host salvo que quieras `mongosh` u otra herramienta solo en el sistema.

## Solución de problemas

- **No conecta desde el PC:** usa `localhost`, no `myDB` ni `mongo` (esos nombres resuelven solo dentro de la red de Docker).
- **Error de autenticación:** comprueba `authSource=admin` y que usuario/contraseña coincidan con `.env`.
- **TablePlus solo deja editar URL:** es normal; pega la URI completa `mongodb://...`, no solo `localhost`.
- **mongo-express no carga:** `docker compose ps` y `docker compose logs mongoExpress`.
- **Puerto ocupado:** cambia `MONGO_PORT` o `MONGO_EXPRESS_PORT` en `.env`.
- **Cambié `MONGO_INITDB_DATABASE` y no se aplica:** las variables `MONGO_INITDB_*` solo corren con **volumen vacío**; tras cambiar nombre de base inicial suele hacer falta `docker compose down -v` y volver a subir (pierdes datos del volumen).

## Licencia y autor

Uso educativo y desarrollo local.

**Autor:** Yamil G. Zaracho R.
