API REST – Tienda de Streaming de Videos

Este repositorio contiene el backend de una aplicación web para una tienda dedicada a la **venta y alquiler de videos** mediante streaming. La solución está desarrollada en **Python** utilizando **Django REST Framework**, y expone múltiples APIs para gestionar los recursos principales del negocio.

## Tabla de contenidos

- [Características](#características)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Uso](#uso)
- [Endpoints principales](#endpoints-principales)
- [Contribuciones](#contribuciones)
- [Licencia](#licencia)

## Características

- Registro y autenticación de clientes.
- Gestión de catálogo de discos y artistas.
- Funcionalidad para alquiler y venta de videos.
- APIs RESTful para cada recurso principal.
- Integración con base de datos SQL Server.

## Tecnologías utilizadas

- Python 3.12+
- Django 4.x
- Django REST Framework
- SQL Server 2022
- PyODBC / django-mssql-backend (conector DB)
- JWT (para autenticación de usuarios)

## Estructura del proyecto

### Paso 1.1: Crear y Activar el Entorno Virtual

Es fundamental aislar las dependencias de este proyecto.

```bash
# Crear el entorno virtual (llamado .venv)
python -m venv .venv

# Activar el entorno virtual

# En Windows (CMD o PowerShell):
.venv\Scripts\activate
```

Verás que `(.venv)` aparece al inicio de tu *prompt* en la terminal, indicando que el entorno está activo.

### Paso 1.2: Instalar Dependencias Principales

Instalaremos Django, Django REST Framework y las librerías necesarias para SQL Server y JWT.

```bash
# Core de Django y DRF
pip install django djangorestframework

# Dependencia para SQL Server
# Usaremos django-mssql-backend como el adaptador de Django
# Necesitarás tener el driver de ODBC de SQL Server instalado en tu sistema.
#pip install django-mssql-backend pyodbc
pip install mssql-django
# Autenticación JWT
pip install djangorestframework-simplejwt
```

## 2\. Estructura y Creación del Proyecto Django 🏗️

Ahora creamos la estructura base de Django.

### Paso 2.1: Crear el Proyecto y la Aplicación

Nombraremos el proyecto principal `config` y la aplicación donde irá la lógica de nuestra base de datos (DB) `renta`.

```bash
# Crear el proyecto Django (el contenedor de configuración)
django-admin startproject config .

# Crear la aplicación principal de la API
python manage.py startapp renta
```

Tu estructura de directorios ahora debe ser:

```
rentadora_api/
├── config/             # Configuración principal (settings.py, urls.py)
├── renta/              # Aplicación de la API (models.py, views.py)
├── .venv/              # Entorno virtual
├── manage.py           # Herramienta de línea de comandos de Django
└── ...
```
## 3\. Configuración del Proyecto (`settings.py`) ⚙️

Edita el archivo **`config/settings.py`** para registrar las aplicaciones, configurar la base de datos de SQL Server y añadir la autenticación JWT.

### Paso 3.1: Registrar Aplicaciones

Agrega `rest_framework`, `renta`, y `rest_framework_simplejwt` a la lista `INSTALLED_APPS`:

Cada carpeta representa una aplicación Django modular que expone su propia API REST.

## Instalación

1. Clona el repositorio:

bash
git clone https://github.com/tu-usuario/video_store_DRF.git
cd video_store_DFR
