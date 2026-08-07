

# Plantilla de Servicio de IA

¡Bienvenido al repositorio AI Service Template! Esta plantilla está diseñada para crear servicios de IA utilizando FastAPI como servidor de API REST, junto con Docker y docker-compose para la contenedorerización.

## Carpetas Principales

- **app:** Aquí se encuentra el código principal de la aplicación.
  - **app/assets:** Contiene activos, archivos e imágenes.
  - **app/controllers:** Contiene los controladores y el código de lógica del servidor.
  - **app/errors:** Alberga las definiciones de respuestas de error.
  - **app/routers:** Routers para definir las rutas de la API.
  - **app/schemas:** Esquemas de Pydantic para la API.
  - **app/utils:** Aquí se encuentran cualquier función de utilidad adicional.
  - **app/models:** Almacena los modelos de IA aquí.
  - **app/main.py:** El archivo principal de FastAPI.

- **docs:** Documentación del código generada automáticamente. No modifiques este directorio; se genera usando `make docs`.

- **tests:** Carpeta principal para pruebas unitarias y de integración.

## Configuración

### Usando setup.sh

Ejecuta el script `setup.sh` para crear un entorno Conda, instalar las dependencias principales y de desarrollo, y ejecutar el proyecto.

### Usando Makefile

1. **Crea un entorno Conda:**
    ```sh
    conda create -n your-project-name python=3.11
    ```

2. **Instala las dependencias:**
    ```sh
    make install-deps
    make install-dev-deps
    ```

3. **Ejecuta el proyecto:**
    ```sh
    make run
    ```

Siéntete libre de explorar las carpetas y utilizar la estructura para crear servicios de IA robustos con FastAPI. ¡Diviértete programando!


## Linting

Antes de realizar cualquier commit, se recomienda ejecutar el proceso de linting utilizando el siguiente comando:

```bash
make lint
```

Este comando ejecutará las verificaciones de linting basadas en las configuraciones especificadas en los archivos mypy.ini y .flake8. Estas configuraciones definen reglas para mypy y flake8 para garantizar la consistencia del código, el cumplimiento del estilo y la verificación de tipos en todo el proyecto.

## Crear un Nuevo Proyecto de Servicio de IA

1. clone this repo
```bash
git clone http://172.31.112.27/ai-services/ai-service-template.git
```

2. change the remote to your-project
```bash
git remote rename origin template
git remote add origin http://172.31.112.27/ai-services/your-service-project.git
```

3. cambia el nombre de `ai-service-template` en las siguientes ubicaciones por el nombre del servicio de tu proyecto.
- docker-compose.yml
- Makefile
- setup.sh
- README.md
- interface.py
- main.py (docstring, fastapi y endpoint raíz)
- utils/eureka.py (app-name)

Busca `ai-service-template` para asegurarte de que lo has renombrado correctamente al nombre de tu proyecto.

4. Crea el entorno conda y ejecuta el archivo `setup.sh` para instalar las dependencias.
```bash
./setup.sh
```

5. Comienza creando un archivo de router en `routers` y agrega tu router en `routers/__init__.py`. Utiliza el ejemplo `version_router`.

6. Utilizamos desarrollo trunk-based. Puedes crear ramas de características (feature branches) y fusionar esas actualizaciones frecuentes en `main`, o hacer push directamente a main.

7. Usa `main` como nombre de rama predeterminado.

8. Usa `make lint` antes de cada commit y resuelve los errores de `mypy` y `flake8`.

9. Genera la documentación después de desarrollar las funcionalidades y clases principales.

```bash
make docs

pdoc -f --html --output-dir docs --config show_source_code=False app/
```

10. Agrega la interfaz de gradio después de desarrollar la API del servicio.

11. Actualiza el dockerfile y genera la imagen de Docker.
```bash
make build-docker
```

12. Crea los esquemas de Pydantic para la entrada y salida de tus APIs.


## Versionado

[Python Semantic Release (PSR)](https://python-semantic-release.readthedocs.io/en/latest/) es una herramienta que puede actualizar automáticamente los números de versión basándose en palabras clave que encuentra en los mensajes de commit. La idea es utilizar un formato y una sintaxis estandarizados para los mensajes de commit, los cuales PSR puede analizar para determinar cómo incrementar el número de versión. El formato predeterminado de mensajes de commit utilizado por PSR es el [estilo de commit de Angular](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#commit-message-format), que se ve así:

```bash
<type>(optional scope): short summary in present tense

(optional body: explains motivation for the change)

(optional footer: note BREAKING CHANGES here, and issues to be closed)
```

`<type>` hace referencia al tipo de cambio realizado y suele ser uno de los siguientes:

* `feat`: Una nueva característica.

* `fix`: Una corrección de error.

* `docs`: Cambios en la documentación.

* `style`: Cambios que no afectan el significado del código (espacios en blanco, formato, puntos y comas faltantes, etc).

* `refactor`: Un cambio de código que no corrige un error ni añade una característica.

* `perf`: Un cambio de código que mejora el rendimiento.

* `test`: Cambios en el framework de pruebas.

* `build`: Cambios en el proceso de compilación o herramientas.

`scope` es una palabra clave opcional que proporciona contexto sobre dónde se realizó el cambio. Puede ser cualquier cosa relevante para tu paquete o flujo de trabajo de desarrollo (por ejemplo, podría ser el nombre del módulo o la función afectada por el cambio).

Diferentes textos en el mensaje de commit harán que PSR genere diferentes tipos de versiones:

* Un `<type>` de `fix` activa un incremento de versión patch, por ejemplo:

```bash
$ git commit -m "fix(mod_plotting): fix confusing error message in \
                 plot_words"
```

* Un `<type>` de `feat` activa un incremento de versión minor, por ejemplo:

```bash
$ git commit -m "feat(package): add example data and new module to \
                 package"
```

* El texto `BREAKING CHANGE`: en el `footer` activará una versión major, por ejemplo:

```bash
$ git commit -m "feat(mod_plotting): move code from plotting module \
                 to pycounts module
$ 
$ BREAKING CHANGE: plotting module wont exist after this release."
```

### commands

Para lanzar una nueva versión usando semantic-release puedes usar el siguiente comando make.

```bash
make version
```

Los comandos detallados para usar semantic-release.

```bash

# default use this command: to update the version, commit and push the version change
semantic-release version --no-tag --no-vcs-release

# to show the next version only
semantic-release -vv --noop version --print

# show the next version updating patch
semantic-release version --patch --print

# to forcefully update the patch number
semantic-release version --patch --no-tag --no-vcs-release

# show the next version updating minor
semantic-release version --minor --print

# to forcefully update the minor number
semantic-release version --minor --no-tag --no-vcs-release

# show the next version updating major
semantic-release version --major --print

# to forcefully update the major number
semantic-release version --major --no-tag --no-vcs-release
```
