# API de tareas

Aplicación de laboratorio del curso SOFT-756 (Implementación de CI/CD y Prácticas DevOps). Es una
API pequeña en Python (Flask) que guarda tareas en memoria. El código de la aplicación casi no
cambia durante el curso: lo que crece es el **pipeline** que la construye, la prueba, la empaqueta
y la despliega.

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/health` | `{"estado": "ok"}` si la API está viva |
| GET | `/version` | Versión desplegada y ambiente (`APP_VERSION`, `APP_ENV`) |
| GET | `/tareas` | Lista de tareas |
| GET | `/tareas/<id>` | Una tarea, o 404 |
| POST | `/tareas` | Crea una tarea con `{"titulo": "..."}`; 201, o 400 si el título no es válido |

Si la variable `API_TOKEN` tiene valor, `POST /tareas` exige el encabezado
`Authorization: Bearer <token>`. Las lecturas no lo exigen.

## Configuración

| Variable | Para qué sirve | Valor por defecto |
|---|---|---|
| `APP_ENV` | Nombre del ambiente (desarrollo, staging, produccion) | `desarrollo` |
| `APP_VERSION` | Versión que reporta `/version` | `dev` |
| `API_TOKEN` | Token que protege `POST /tareas` | sin valor (no se exige) |

## Correr en local

Requisitos: Python 3.10 o posterior, Git y una terminal Bash (en Windows, **Git Bash**).

```bash
python -m venv .venv
source .venv/bin/activate          # en Windows (Git Bash): source .venv/Scripts/activate
python -m pip install -r requirements-dev.txt
bash scripts/pruebas.sh            # corre las pruebas
python -m flask --app app run --port 8000
```

Con la API en marcha, en otra terminal:

```bash
bash scripts/smoke.sh http://localhost:8000
```

Resultado esperado:

```text
Smoke test contra http://localhost:8000
OK /health
OK /version -> {"ambiente":"desarrollo","version":"dev"}
OK /tareas
Smoke test superado
```

## Estructura

```text
app/            código de la API (config.py lee las variables de entorno)
tests/          pruebas con pytest
scripts/        pruebas.sh y smoke.sh: los mismos comandos en local y en el pipeline
docs/           documentación del flujo de entrega
requirements.txt       dependencias de la aplicación, con versión fija
requirements-dev.txt   dependencias para desarrollar y probar
```
## Despliegue y rollback del

- ### [x] El tamaño de la imagen con `python:3.12` y con `python:3.12-slim`, y la elección.

* python:3.12: 414MB
* python:3.12-slim 45.5MB
Se ha seleccionado la opcion slim, ya que es una imagen mucho mas pequena, y solo tiee Python


- ### - [x] La justificación de cada línea del `.dockerignore`.


.git: excluye archivos de configuracion de GitHub
.github: excluye archivos de configuracion de GitHub 
.venv: excluye entornos virtuales 
venv: excluye entornos virtuales
**/__pycache__: excluye archivos temporales de Python
**/*.pyc: excluye extensiones .pvc
.pytest_cache: excluye cache del archivo anteriormente mencionados
.ruff_cache: exluye cache de ruff
.coverage: excluye partes de codigo ejecutadas por las pruebas coverage
htmlcov: exclue reporte de coberturas en formato HTML
reportes: exluye el directorio reportes
tests: exclueye el directorio tests
.env: exclue archivo de variables de entorno

- ### - [x] Cómo saber de qué commit salió una imagen.

Puedo utilizar la terminal, con commandos tales como `git log --oneline` puedo ver los diferentes sha de los commits, y con el commando `git log --format="%H %s"` se puede ver el sha completo
La inyeccion de este sha, se realiza en el Rollback, y esta definido en el job rollback

- ### - [x] Cuándo conviene el rollback y cómo se lanza.

El roolback se lanza cuando se ha detectado un error en algunos de los pipelines durante la ejecucion. Y se utiliza el sha del ultimo commit, no de merge a main, sino del ultimo que fue ejecutado de forma exitosa 

## 3. Uso de IA

<"No se usó IA".>

