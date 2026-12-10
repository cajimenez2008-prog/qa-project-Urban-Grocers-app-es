# Pruebas Automatizadas API Urban Grocers - Creación de Kits

Este proyecto contiene pruebas automatizadas en Python para validar la creación de kits personales dentro de una cuenta de usuario en la aplicación **Urban Grocers** (`POST /api/v1/kits`).

## Estructura del proyecto

* `configuration.py`: Contiene la URL base del servidor y las rutas de la API.
* `data.py`: Define los encabezados y los cuerpos de solicitud base para usuarios y kits.
* `sender_stand_request.py`: Contiene las funciones que realizan las peticiones HTTP (`POST`) para crear usuarios y kits.
* `create_kit_name_kit_test.py`: Incluye las 9 pruebas automatizadas (positivas y negativas) de la lista de comprobación para el campo `name`.

## Requisitos e instalación

1. Tener instalado **Python 3** y las librerías `pytest` y `requests`:
   ```bash
   pip install pytest requests
   ```
2. Actualizar la variable `URL_SERVICE` en `configuration.py` con la URL activa del servidor de pruebas.

## Ejecución de las pruebas

Desde la terminal en la carpeta raíz del proyecto, ejecuta:

```bash
pytest create_kit_name_kit_test.py
```
