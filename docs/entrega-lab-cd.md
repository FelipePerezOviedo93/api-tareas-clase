# Laboratorio de empaquetado y despliegue

<!-- Al terminar, este archivo va al repositorio como docs/entrega-lab-cd.md (consigna del Laboratorio de empaquetado y despliegue, paso 10). -->

> **Cómo completar esta plantilla**
>
> Cada texto que está entre los signos **menor que** y **mayor que** se reemplaza por lo que se pide,
> incluidos los dos signos. El resto queda como está.
>
> | Signo | Nombre |
> |:---:|---|
> | `<` | menor que |
> | `>` | mayor que |
>
> Ejemplo, con `mi-usuario` en lugar del usuario de GitHub:
>
> | En la plantilla | Ya completado |
> |---|---|
> | `https://github.com/<usuario>/api-tareas/tree/lab-cd` | `https://github.com/mi-usuario/api-tareas/tree/lab-cd` |
>
> En la vista previa, algunos de esos textos no se muestran, porque se leen como código HTML. En el editor
> siempre se ven.

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-cd` | https://github.com/<FelipePerezOviedo93>/api-tareas/tree/lab-cd |
| Imagen en GHCR con el tag del SHA (paquete con visibilidad pública) | <https://github.com/FelipePerezOviedo93/api-tareas-clase/pkgs/container/api-tareas-clase> |
| Ejecución completa en verde, con la aprobación de producción | <https://github.com/FelipePerezOviedo93/api-tareas-clase/actions/runs/46760664786> |
| Ejecución con la versión defectuosa: staging en rojo y producción sin correr | <https://github.com/FelipePerezOviedo93/api-tareas-clase/actions/runs/45531927830> |
| Ejecución del rollback | <https://github.com/FelipePerezOviedo93/api-tareas-clase/actions/runs/45534102417/job/138936338683> |

## 2. Lo que está en el README

La sección **Despliegue y rollback** del `README.md` tiene (marcar con `x` cuando esté):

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
