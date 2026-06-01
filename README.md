# Calculadora de Ecuaciones Diferenciales

Aplicación web desarrollada con Flask para resolver y visualizar diferentes modelos de ecuaciones diferenciales.

## Funcionalidades

- Enfriamiento de Newton
- Crecimiento poblacional
- Decaimiento exponencial
- Ecuaciones lineales de primer orden
- Ecuaciones exactas
- Problemas de mezclas
- Interfaz web responsive
- API REST mediante Flask

## Tecnologías

- Python
- Flask
- Flask-CORS
- SymPy
- NumPy
- Matplotlib
- Gunicorn

## Estructura del proyecto

```
backend/
├── app.py
├── requirements.txt
├── modelos/
├── routes/
└── utils/

frontend/
├── static/
└── templates/
```

## Ejecución local

```bash
pip install -r backend/requirements.txt
python backend/app.py
```

## Despliegue en Render

La aplicación incluye un archivo `render.yaml`.

Start Command:
```bash
gunicorn backend.app:app
```

Build Command:
```bash
pip install -r backend/requirements.txt
```