# MapUPP — Backend REST API

API REST construida con **Python, Flask y MongoDB (PyMongo)** que sirve datos de alumnos y horarios con coordenadas para el cliente móvil nativo **[MapUPP_Kotlin](https://github.com/ADanicode/MapUPP_Kotlin)**.

## Stack Tecnológico

- **Runtime:** Python `3.11.10` (`runtime.txt`)
- **Framework Web:** Flask `3.1.2` + Flask-CORS `6.0.2`
- **Base de Datos:** MongoDB vía PyMongo `4.16.0` (`dnspython` para URIs SRV)
- **Servidor WSGI:** Gunicorn `25.1.0`

## Estructura del Proyecto

```text
MapUPP/
├── requirements.txt               # Dependencias fijadas para despliegue
├── runtime.txt                    # Versión de Python (3.11.10)
└── flask/
    ├── __init__.py
    └── backend/
        ├── app.py                 # Factory create_app() y registro de blueprints
        ├── config.py              # Configuración de conexión
        ├── requirements.txt
        ├── database/
        │   └── mongo.py           # Helper get_db() para MongoDB
        ├── models/
        │   ├── horario.py         # Validación de campos de horario y coordenadas
        │   └── user.py
        └── routes/
            ├── users.py           # Blueprint registrado (login y alta de alumnos)
            ├── horarios.py        # Blueprint registrado (consulta y alta de horarios)
            └── auth.py            # Módulo de login adicional (no registrado en app.py)
```

## Endpoints Registrados en `app.py`

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/login` | Autentica a un alumno por `matricula` y `password`, retornando `nombre`, `matricula` y `grupo`. |
| `POST` | `/api/users` | Registra un nuevo alumno (`name`, `matricula`, `password`, `grupo`). |
| `GET` | `/api/horarios/<grupo>` | Obtiene el listado de clases y coordenadas asociadas a un grupo. |
| `POST` | `/api/horarios` | Registra una clase validando los campos obligatorios (`materia`, `aula`, `horario`, `dia`, `grupo`, `coordinates`). |

## Ejecución Local

> **Nota de seguridad:** No almacenes cadenas de conexión con credenciales reales en el código fuente. Configura tu propia URI de MongoDB mediante variable de entorno antes de ejecutar o desplegar en producción, y considera añadir hashing de contraseñas (`bcrypt`/`argon2`) y autenticación basada en tokens si el proyecto evoluciona más allá del ámbito académico.

```bash
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
python flask/backend/app.py
```

Por defecto, `app.py` escucha en `0.0.0.0` usando la variable de entorno `PORT` (respaldo `5000`).

## Repositorio Relacionado

- Cliente móvil Android (Kotlin / Jetpack Compose / Mapbox v11): **[ADanicode/MapUPP_Kotlin](https://github.com/ADanicode/MapUPP_Kotlin)**

## Autor

**Angel Daniel Meneses Castilleja** · [admc.systems](https://admc.systems) · [LinkedIn](https://www.linkedin.com/in/a-d-m-c) · [GitHub](https://github.com/ADanicode)
