# Sistema de Reservas de Club Deportivo

API REST para administrar canchas, socios y reservas de fútbol, tenis y pádel en el Club Deportivo Encuentro.

Proyecto backend grupal de Introducción al Desarrollo de Software (FIUBA) 2026, cátedra Lanzillotta.

**Tecnologías:** Python, Flask, MySQL, Docker y Postman.

## Funcionalidades

- Alta, consulta y actualización de canchas y socios, y eliminación de canchas sin reservas.
- Consulta de canchas disponibles por fecha y horario.
- Reservas sin superposiciones por cancha ni por socio.
- Cálculo del importe, conservando la tarifa del momento de la reserva.
- Estados de reserva: confirmada, cancelada y finalizada.
- Listados con filtros y paginación (HATEOAS).

## Mi aporte (Lucía Hernández Tamagno)

Desarrollo del módulo de reservas en las distintas capas de la aplicación:

- **Rutas:** creación, consulta, listado y cambio de estado de reservas.
- **Validaciones:** datos de entrada, horarios y duración.
- **Reglas de negocio:** control de superposiciones, cálculo del importe y transiciones de estado.
- **Acceso a datos:** consultas SQL de reservas.

## Equipo

Proyecto realizado por 9 integrantes:
- Gastón Roberti
- Leandro Piccicacco
- Tiago Elias Melilli
- Alexis Martin Blazek
- Agustín Perata
- Cristian Nahuel Daglio
- Juan Francisco Skanata
- Baltazar Marani
- Lucía Hernández Tamagno

## Requisitos previos

- Docker y Docker Compose.
- Python 3.
- Postman, para las pruebas.

## 1. Base de datos (Docker)

```bash
# Iniciar el contenedor en segundo plano
docker compose up -d

# Ver si la base está corriendo
docker compose ps

# Detener el contenedor
docker compose down
```

Ver las tablas (usuario y contraseña `root`, solo para el entorno local):

```bash
docker exec -i mysql-club mysql -u root -proot -e "SHOW TABLES FROM Club_Deportivo;"
```

Modo interactivo:

```bash
docker exec -it mysql-club mysql -u root -p
```

```sql
USE Club_Deportivo;
SHOW TABLES;
SELECT * FROM <nombre_de_tabla>;
```

## 2. Configuración inicial del entorno

Se ejecuta una sola vez, al clonar el repositorio.

### Opción A: virtualenv

```bash
# Windows
setup_virtualenv.bat

# Linux / macOS
chmod +x setup_virtualenv.sh
./setup_virtualenv.sh
```

### Opción B: pipenv

```bash
# Windows
setup_pipenv.bat

# Linux / macOS
chmod +x setup_pipenv.sh
./setup_pipenv.sh
```

## 3. Activar y desactivar el entorno virtual

| Acción | virtualenv | pipenv |
|---|---|---|
| Activar en Windows | `.venv\Scripts\activate` | `python -m pipx run pipenv shell` |
| Activar en Linux / macOS | `source .venv/bin/activate` | `pipenv shell` |
| Desactivar | `deactivate` | `exit` |

## 4. Ejecutar la aplicación

Con la base levantada y el entorno configurado:

```bash
# virtualenv (con el entorno activado)
python app.py

# pipenv en Windows
python -m pipx run pipenv run python app.py

# pipenv en Linux / macOS
pipenv run python app.py
```

## 5. Pruebas con Postman

Con la base levantada (con sus datos de prueba) y la aplicación corriendo:

1. En Postman, ir a **File → Import**.
2. Elegir el archivo JSON de la carpeta `test`.
3. Recorrer las subcarpetas de cada endpoint y sus métodos.

En la carpeta `test` están también los archivos de cada endpoint, con las pruebas cargadas, las no cargadas y los resultados esperados.
