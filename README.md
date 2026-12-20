# Inteligencia Artificial y Big Data

**Curso de Especialización en Inteligencia Artificial y Big Data**  
CIDEAD · Curso académico 2026-2027

Repositorio académico de ejercicios, prácticas y proyectos desarrollados durante el curso de especialización.

El objetivo es documentar el aprendizaje progresivo y facilitar la consulta, ejecución y evaluación de las actividades.

## Programación de Inteligencia Artificial

| Actividad | Descripción | Tecnologías | Estado |
|---|---|---|---|
| [PIA01](PIA01/) | Introducción a Python y primer programa | Python | Publicada |
| [PIA02](PIA02/) | Integración con modelos de inteligencia artificial generativa | Python, Gemini API | Publicada |
| [PIA03](PIA03/) | Introducción a los notebooks | Python, Jupyter | Publicada |
| [PIA04](PIA04/) | Actividad 04 | Pendiente | Pendiente |
| [PIA05](PIA05/) | Actividad 05 | Pendiente | Pendiente |
| [PIA06](PIA06/) | Actividad 06 | Pendiente | Pendiente |
| [PIA07](PIA07/) | Actividad 07 | Pendiente | Pendiente |
| [PIA08](PIA08/) | Actividad 08 | Pendiente | Pendiente |
| [PIA09](PIA09/) | Actividad 09 | Pendiente | Pendiente |

## Entorno de desarrollo

- Python 3.12
- Visual Studio Code
- JupyterLab
- Google GenAI SDK
- Git y GitHub
- Windows 11 y macOS

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/acruzca/IABD.git
cd IABD
```

### 2. Crear el entorno virtual

#### Windows 11 — PowerShell

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

#### macOS

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar las dependencias

```bash
python -m pip install -r requirements.txt
```

## Ejecución de las actividades

### PIA01 — Introducción a Python

```bash
python PIA01/HolaMundo.py
```

### PIA02 — Inteligencia artificial generativa

Para ejecutar esta actividad se necesita una clave propia de Google Gemini configurada mediante la variable de entorno `GEMINI_API_KEY`.

La clave puede obtenerse desde [Google AI Studio](https://aistudio.google.com/apikey).

Consulta de modelos disponibles:

```bash
python PIA02/modelos.py
```

Ejecución del ejercicio:

```bash
python PIA02/proyecto.py
```

El uso de la API está sujeto a las condiciones y cuotas del proveedor.

### PIA03 — Jupyter Notebook

El notebook puede consultarse directamente desde GitHub.

[Abrir Notebook_00.ipynb](PIA03/Notebook_00.ipynb)

Para ejecutarlo localmente:

```bash
python -m jupyterlab
```

## Gestión de credenciales

Las claves de API deben configurarse individualmente en cada equipo.

Los entornos virtuales, las credenciales y los archivos temporales se excluyen del control de versiones mediante `.gitignore`.

Antes de publicar una actividad se revisará su contenido, incluidas las salidas de los notebooks.

## Autor

**Antonio Cruz Cánovas**

Técnico Superior en Desarrollo de Aplicaciones Web.

Curso de Especialización en Inteligencia Artificial y Big Data.

[Perfil de GitHub](https://github.com/acruzca)
