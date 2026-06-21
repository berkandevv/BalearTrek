# BalearTrek

BalearTrek es una aplicación web para descubrir y organizar **excursiones (treks)
por las Islas Baleares**: catálogo de rutas, encuentros guiados, lugares
destacables sobre mapa, valoraciones y comentarios. Este repositorio reúne el
entorno Docker de desarrollo junto con el backend (Laravel) y el frontend
(React).

## Funcionalidades principales

- Catálogo de excursiones con filtros por isla, zona y municipio, búsqueda,
  ordenación y paginación.
- Ficha de excursión con ruta, ubicación, lugares destacables (con coordenadas
  GPS y mapa), encuentros y métricas de valoración.
- Encuentros guiados con fechas, periodo de inscripción, guía y participantes.
- Registro e inicio de sesión de usuarios, con autogestión de la cuenta.
- Inscripción y cancelación en encuentros para usuarios autenticados.
- Comentarios y puntuaciones (escala 0-5) en las excursiones.
- Área privada con perfil, historial de encuentros y valoraciones.
- Panel web de administración (Laravel) para gestionar excursiones, encuentros,
  lugares, municipios, usuarios y comentarios.

## Tecnologías

- Laravel 12, PHP 8.3 y Laravel Sanctum
- React 19, Vite 7 y Tailwind CSS 3
- MySQL 8
- Nginx
- Docker Compose

## Estructura del repositorio

| Directorio | Descripción |
| --- | --- |
| `backend/` | Backend Laravel, API REST y panel de administración |
| `frontend/` | Frontend React (SPA) servido con Vite |

## Requisitos

- Git
- Docker Desktop o Docker Engine con Docker Compose

## Instalación

Clona el repositorio incluyendo los submódulos (`backend` y `frontend`):

```bash
git clone --recurse-submodules git@github.com:berkandevv/BalearTrek.git
cd BalearTrek
```

Si ya habías clonado el repositorio sin los submódulos:

```bash
git submodule update --init --recursive
```

## Arranque rápido

Con Docker iniciado, ejecuta:

```bash
./start-demo.sh
```

Si el sistema muestra un error de permisos al ejecutar el script, concede
permiso de ejecución una vez y vuelve a lanzarlo:

```bash
chmod +x start-demo.sh
./start-demo.sh
```

El script prepara automáticamente el entorno local:

1. Crea `backend/.env` si todavía no existe.
2. Configura la conexión del backend con MySQL dentro de Docker.
3. Detiene los contenedores anteriores del proyecto sin borrar los volúmenes.
4. Construye la imagen PHP y levanta MySQL, PHP-FPM y Nginx.
5. Instala las dependencias Composer (solo en el primer arranque).
6. Genera `APP_KEY` si es necesario.
7. Recrea la base de datos y carga los datos demo.
8. Levanta los servidores Vite del frontend React y del panel Laravel.

> [!WARNING]
> El script ejecuta `php artisan migrate:fresh --seed --force`. Cada ejecución
> elimina las tablas existentes y vuelve a cargar los datos demo. Úsalo solo
> para desarrollo local.

## URLs locales

| Servicio | URL |
| --- | --- |
| Frontend React | [http://localhost:5173](http://localhost:5173) |
| Backend Laravel / Panel admin | [http://localhost:8000](http://localhost:8000) |

## Usuarios demo

| Rol | Email | Contraseña |
| --- | --- | --- |
| Administrador | `admin@baleartrek.com` | `12345678` |
| Guía | `marbonas@baleartrek.com` | `12345678` |
| Visitante | cualquier email `@example.*` sembrado | `password` |

El administrador accede al panel web Laravel desde
[http://localhost:8000/login](http://localhost:8000/login). Los visitantes y
guías se usan desde el frontend React. Hay más cuentas de guía (con contraseñas
propias) y 100 visitantes generados automáticamente.

## Servicios Docker

| Servicio | Descripción |
| --- | --- |
| `database` | Base de datos MySQL de BalearTrek |
| `backend` | Backend Laravel servido con PHP-FPM |
| `nginx` | Servidor Nginx expuesto en el puerto `8000` |
| `frontend` | Servidor Vite del frontend React en el puerto `5173` |
| `backend-vite` | Servidor Vite de los assets Laravel en el puerto `5174` |

Comandos útiles:

```bash
docker compose ps
docker compose logs -f
docker compose down
```

## Estructura de datos

El backend incluye seeders que cargan datos demo (islas, zonas, municipios,
excursiones, lugares, usuarios y encuentros) desde JSON en
`backend/database/seeders/data/`. El orden lo define `DatabaseSeeder`:
roles → islas → zonas → municipios → usuarios (admin + guías) → excursiones →
lugares → 100 visitantes (factory).

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta [LICENSE](backend/LICENSE).
